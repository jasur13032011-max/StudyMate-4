# StudyMate-4
StudyMate loyihasida Telegram botni Django ORM va **bir xil PostgreSQL bazasiga** ulash, `Profile` modelini yaratish hamda `/link KOD` va `/topshiriqlar` buyruqlarini ishlash tartibi quyida keltirilgan.

---

### 1. `Profile` modeli va migratsiya

`Profile` modelida `user`, `telegram_chat_id` (`BigIntegerField`, unikal) va `link_kodi` (`CharField`, bog'langandan keyin `None` bo'ladi) maydonlari bo'ladi.

#### `backend/tasks/models.py`

```python
import secrets
from django.conf import settings
from django.db import models


def generate_token_key() -> str:
    return secrets.token_hex(32)


class Token(models.Model):
    key = models.CharField(
        max_length=64,
        unique=True,
        db_index=True,
        default=generate_token_key,
    )
    user = models.OneToOneField(
        settings.AUTH_USER_MODEL,
        on_delete=models.CASCADE,
        related_name="auth_token",
    )
    created_at = models.DateTimeField(auto_now_add=True)

    def __str__(self) -> str:
        return f"{self.user.username} — {self.key[:10]}..."


class Topshiriq(models.Model):
    user = models.ForeignKey(
        settings.AUTH_USER_MODEL,
        on_delete=models.CASCADE,
        related_name="topshiriqlar",
    )
    sarlavha = models.CharField(max_length=200)
    bajarildi = models.BooleanField(default=False)
    yaratilgan_vaqt = models.DateTimeField(auto_now_add=True)

    def __str__(self) -> str:
        return f"{self.sarlavha} ({self.user.username})"


class Profile(models.Model):
    user = models.OneToOneField(
        settings.AUTH_USER_MODEL,
        on_delete=models.CASCADE,
        related_name="profile",
    )
    telegram_chat_id = models.BigIntegerField(
        unique=True,
        null=True,
        blank=True,
        db_index=True,
    )
    link_kodi = models.CharField(
        max_length=32,
        unique=True,
        null=True,
        blank=True,
        db_index=True,
    )

    def __str__(self) -> str:
        return f"{self.user.username} (chat_id={self.telegram_chat_id})"

```

Migratsiyalarni yaratish va PostgreSQL'ga qo'llash:

```bash
python manage.py makemigrations
python manage.py migrate

```

---

### 2. Django va Telegram botni bir xil PostgreSQL bazasiga ulash

Bot ham, Django backend ham `DJANGO_SETTINGS_MODULE` orqali bitta `settings.py` (va bitta `.env` / muhit o'zgaruvchilari) dan foydalanishi kerak — alohida SQLite fayl ishlatilmasin.

#### `backend/studymate_project/settings.py` (PostgreSQL sozlamasi)

```python
import os

DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.postgresql",
        "NAME": os.environ.get("POSTGRES_DB", "studymate_db"),
        "USER": os.environ.get("POSTGRES_USER", "studymate_user"),
        "PASSWORD": os.environ.get("POSTGRES_PASSWORD", ""),
        "HOST": os.environ.get("POSTGRES_HOST", "localhost"),
        "PORT": os.environ.get("POSTGRES_PORT", "5432"),
    }
}

```

---

### 3. `telegram_bot/bot.py` (`django.setup()` va buyruqlar)

Muhim qoida: avval `sys.path` va `os.environ.setdefault("DJANGO_SETTINGS_MODULE", ...)` sozlanadi, **`django.setup()` chaqiriladi**, va **faqat shundan keyin** Django modellar (`Profile`, `Topshiriq`) import qilinadi.

Quyidagi misol `python-telegram-bot` (`v21+`, asinxron) asosida yozilgan. `sync_to_async` Django ORM so'rovlarini xavfsiz bajarish uchun ishlatiladi.

```python
import os
import sys
from pathlib import Path

BASE_DIR = Path(__file__).resolve().parent.parent
BACKEND_DIR = BASE_DIR / "backend"
if str(BACKEND_DIR) not in sys.path:
    sys.path.insert(0, str(BACKEND_DIR))

os.environ.setdefault("DJANGO_SETTINGS_MODULE", "studymate_project.settings")

import django

django.setup()

# django.setup() chaqirilgandan KEYIN modellarni import qilamiz
from asgiref.sync import sync_to_async
from telegram import Update
from telegram.ext import ApplicationBuilder, CommandHandler, ContextTypes

from tasks.models import Profile, Topshiriq


@sync_to_async
def link_account_by_code(code: str, chat_id: int) -> tuple[bool, str]:
    normalized_code = code.strip()
    if not normalized_code:
        return False, "Foydalanish: `/link KOD` — web saytdagi kodingizni kiriting."

    try:
        profile = Profile.objects.select_related("user").get(link_kodi=normalized_code)
    except Profile.DoesNotExist:
        return False, "Bunday `link_kodi` topilmadi yoki u allaqachon ishlatilgan."

    # Agar bu chat_id avval boshqa profilga biriktirilgan bo'lsa, tozalaymiz
    Profile.objects.filter(telegram_chat_id=chat_id).exclude(pk=profile.pk).update(
        telegram_chat_id=None
    )

    profile.telegram_chat_id = chat_id
    profile.link_kodi = None
    profile.save(update_fields=["telegram_chat_id", "link_kodi"])

    return True, f"Hisob muvaffaqiyatli bog'landi! Xush kelibsiz, **{profile.user.username}**."


@sync_to_async
def get_uncompleted_tasks(chat_id: int) -> tuple[bool, str | list[str]]:
    try:
        profile = Profile.objects.select_related("user").get(telegram_chat_id=chat_id)
    except Profile.DoesNotExist:
        return (
            False,
            "Telegram hisobingiz hali StudyMate saytiga bog'lanmagan.\n"
            "Saytdan bog'lash kodini oling va `/link KOD` buyrug'ini yuboring.",
        )

    tasks = list(
        Topshiriq.objects.filter(user=profile.user,ajarildi=False)
        if False
        else Topshiriq.objects.filter(user=profile.user, bajarildi=False).order_by("id")
    )
    return True, [t.sarlavha for t in tasks]


async def start_command(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    if not update.message or not update.effective_chat:
        return
    await update.message.reply_text(
        "Salom! Men **StudyMate** botiman.\n"
        "• Hisobni bog'lash: `/link KOD`\n"
        "• Bajarilmagan topshiriqlar: `/topshiriqlar`",
        parse_mode="Markdown",
    )


async def link_command(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    if not update.message or not update.effective_chat:
        return

    code = context.args[0] if context.args else ""
    ok, message = await link_account_by_code(code=code, chat_id=update.effective_chat.id)
    await update.message.reply_text(message, parse_mode="Markdown")


async def topshiriqlar_command(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    if not update.message or not update.effective_chat:
        return

    linked, result = await get_uncompleted_tasks(chat_id=update.effective_chat.id)
    if not linked:
        await update.message.reply_text(str(result), parse_mode="Markdown")
        return

    titles = list(result)
    if not titles:
        await update.message.reply_text("Sizda hozircha bajarilmagan topshiriqlar yo'q.")
        return

    lines = ["**Bajarilmagan topshiriqlaringiz:**", ""]
    for idx, title in enumerate(titles, start=1):
        lines.append(f"{idx}. {title}")

    await update.message.reply_text("\n".join(lines), parse_mode="Markdown")


def main() -> None:
    bot_token = os.environ.get("TELEGRAM_BOT_TOKEN", "").strip()
    if not bot_token:
        raise RuntimeError("TELEGRAM_BOT_TOKEN muhit o'zgaruvchisi o'rnatilmagan.")

    app = ApplicationBuilder().token(bot_token).build()
    app.add_handler(CommandHandler("start", start_command))
    app.add_handler(CommandHandler("link", link_command))
    app.add_handler(CommandHandler("topshiriqlar", topshiriqlar_command))

    app.run_polling()


if __name__ == "__main__":
    main()

```

---

### 4. Tekshirish tartibi

1. **Baza va migratsiyalar:**
```bash
python backend/manage.py makemigrations
python backend/manage.py migrate

```


2. **Bog'lash kodi yaratish (masalan, Django shell orqali):**
```bash
python backend/manage.py shell -c "from django.contrib.auth import get_user_model; from tasks.models import Profile; u = get_user_model().objects.first(); p, _ = Profile.objects.get_or_create(user=u); p.link_kodi = 'ABC123'; p.save()"

```


3. **Botni ishga tushirish:**
```bash
export POSTGRES_DB=studymate_db POSTGRES_USER=studymate_user POSTGRES_PASSWORD=parol TELEGRAM_BOT_TOKEN=bot_tokeni
python telegram_bot/bot.py

```


4. **Buyruqlarni sinash:**
* Bog'lanmagan holatda `/topshiriqlar` yuborilsa — tushunarli bog'lash xabari chiqadi.
* `/link ABC123` yuborilsa — `telegram_chat_id` saqlanadi va `link_kodi` `None` ga o'zgaradi (`ABC123` qayta ishlamaydi).
* `/topshiriqlar` yuborilsa — faqat shu `user` ning `bajarildi=False` topshiriqlari ko'rinadi.
