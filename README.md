# bot-2
import asyncio
import logging
import re
from os import getenv

from aiogram import Bot, Dispatcher, F
from aiogram.filters import Command, CommandObject, CommandStart
from aiogram.types import Message

logging.basicConfig(level=logging.INFO)

BOT_TOKEN = getenv("BOT_TOKEN", "BU_YERGA_BOT_TOKEN_YOZING")

ADMIN_IDS = [123456789, 987654321]

dp = Dispatcher()


@dp.message(CommandStart())
async def cmd_start(message: Message):
    await message.answer(
        f"Assalomu alaykum, <b>{message.from_user.first_name}</b>! 👋\n"
        "Men Magic F va Command filter'lar bilan ishlaydigan namuna botman.\n"
        "Buyruqlar ro'yxatini ko'rish uchun /help ni bosing.",
        parse_mode="HTML"
    )


@dp.message(Command("help"))
async def cmd_help(message: Message):
    text = (
        "<b>Mavjud buyruqlar:</b>\n"
        "/start — Botni ishga tushirish\n"
        "/help — Yordam oynasi\n"
        "/echo &lt;matn&gt; — Matnni qaytarib yuborish\n"
        "/calc &lt;a&gt; &lt;+-*/&gt; &lt;b&gt; — Oddiy kalkulyator (Masalan: /calc 15 + 7)\n"
        "/weather &lt;shahar&gt; — Ob-havo ma'lumoti (mock)\n"
        "/admin — Faqat adminlar uchun\n\n"
        "<b>Sinab ko'rish uchun matn va fayllar:</b>\n"
        "• Aniq so'zlar: <code>Salom</code>, <code>Qandaysan</code>, <code>Narx</code>\n"
        "• So'z ichida: <code>bot</code> yoki <code>yordam</code> qatnashgan gap\n"
        "• Telefon: <code>+998901234567</code>\n"
        "• Email: <code>test@example.com</code>\n"
        "• Rasm, ovozli xabar, stiker yoki lokatsiya yuboring."
    )
    await message.answer(text, parse_mode="HTML")


@dp.message(Command("echo"))
async def cmd_echo(message: Message, command: CommandObject):
    # CommandObject.args — buyruqdan keyin yozilgan matnni oladi
    if not command.args:
        await message.answer("Iltimos, matn kiriting! Misol: <code>/echo Salom dunyo</code>", parse_mode="HTML")
        return
    await message.answer(f"🔁 Siz yozdingiz: {command.args}")


@dp.message(Command("calc"))
async def cmd_calc(message: Message, command: CommandObject):
    if not command.args:
        await message.answer("Misol uchun: <code>/calc 10 + 5</code>", parse_mode="HTML")
        return

    parts = command.args.split()
    if len(parts) != 3:
        await message.answer("Noto'g'ri format! Namuna: <code>/calc 12 * 4</code>", parse_mode="HTML")
        return

    a_str, op, b_str = parts
    try:
        a = float(a_str)
        b = float(b_str)
        if op == "+":
            res = a + b
        elif op == "-":
            res = a - b
        elif op == "*":
            res = a * b
        elif op == "/":
            if b == 0:
                await message.answer("❌ Nolga bo'lib bo'lmaydi!")
                return
            res = a / b
        else:
            await message.answer("Faqat +, -, *, / amallarini ishlata olasiz.")
            return
        await message.answer(f"🧮 Natija: <b>{a_str} {op} {b_str} = {res:g}</b>", parse_mode="HTML")
    except ValueError:
        await message.answer("❌ Sonlarni to'g'ri kiriting!")


@dp.message(Command("weather"))
async def cmd_weather(message: Message, command: CommandObject):
    city = command.args.strip().lower() if command.args else "toshkent"

    mock_weather = {
        "toshkent": "☀️ Quyoshli, +12°C, shamol 3 m/s",
        "samarqand": "⛅ Qisman bulutli, +10°C, shamol 4 m/s",
        "buxoro": "🌤 Ochiq havo, +14°C, shamol 5 m/s",
        "andijon": "🌧 Yengil yomg'ir, +8°C, shamol 2 m/s",
    }

    info = mock_weather.get(city, f"🌍 {city.title()} shahrida havo +11°C, o'zgaruvchan bulutli (mock).")
    await message.answer(f"<b>Ob-havo ({city.title()}):</b>\n{info}", parse_mode="HTML")


@dp.message(Command("admin"), F.from_user.id.in_(ADMIN_IDS))
async def cmd_admin(message: Message):
    await message.answer("🛡 Xush kelibsiz, Admin! Sizda tizimni boshqarish huquqi bor.")


@dp.message(Command("admin"))
async def cmd_admin_denied(message: Message):
    await message.answer("⛔ Kechirasiz, bu buyruq faqat adminlar uchun.")


@dp.message(F.text == "Salom")
async def exact_salom(message: Message):
    await message.answer("Vaalaykum assalom! Qanday yordam bera olaman?")


@dp.message(F.text == "Qandaysan")
async def exact_how_are_you(message: Message):
    await message.answer("Zo'r, rahmat! O'zingiz yaxshimisiz?")


@dp.message(F.text == "Narx")
async def exact_price(message: Message):
    await message.answer("💰 Bizning xizmatlar narxi 50 000 so'mdan boshlanadi.")


@dp.message(F.text.lower().contains("yordam"))
async def contains_help(message: Message):
    await message.answer("Sizga yordam kerakmi? /help buyrug'ini bosib ko'ring!")


@dp.message(F.text.regexp(r"^\+?998[\s\-]?\d{2}[\s\-]?\d{3}[\s\-]?\d{2}[\s\-]?\d{2}$"))
async def regex_phone(message: Message):
    await message.answer("📞 Siz O'zbekiston telefon raqamini yubordingiz! Ma'lumot qabul qilindi.")


@dp.message(F.text.regexp(r"^[\w\.\-]+@[\w\.\-]+\.\w+$"))
async def regex_email(message: Message):
    await message.answer("📧 Siz elektron pochta manzilini (email) yubordingiz!")

@dp.message(F.photo)
async def handle_photo(message: Message):
    # Eng sifatli rasm o'lchamini olamiz (ro'yxat oxiridagisi)
    best_photo = message.photo[-1]
    await message.answer(f"🖼 Ajoyib rasm! O'lchami: {best_photo.width}x{best_photo.height}px.")


@dp.message(F.voice)
async def handle_voice(message: Message):
    await message.answer(f"🎤 Ovozli xabar qabul qilindi! Davomiyligi: {message.voice.duration} soniya.")


@dp.message(F.sticker)
async def handle_sticker(message: Message):
    await message.answer(f"😄 Zo'r stiker! Emoji: {message.sticker.emoji}")


@dp.message(F.location)
async def handle_location(message: Message):
    lat = message.location.latitude
    lon = message.location.longitude
    await message.answer(f"📍 Lokatsiya qabul qilindi!\nKenglik: {lat}\nUzunlik: {lon}")


@dp.message()
async def catch_all_handler(message: Message):
    await message.answer(
        "🤔 Bu xabarni tushunmadim.\n"
        "Mavjud imkoniyatlarni ko'rish uchun /help buyrug'ini yuboring."
    )


async def main():
    bot = Bot(token=BOT_TOKEN)
    print("Bot ishga tushdi...")
    await dp.start_polling(bot)


if __name__ == "__main__":
    asyncio.run(main())
