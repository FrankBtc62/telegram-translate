KURULUM

pip install python-telegram-bot googletrans==4.0.0-rc1

TÜRKÇE-İNGİLİZCE KOD

from telegram import Update
from telegram.ext import ApplicationBuilder, MessageHandler, ContextTypes, filters
from googletrans import Translator

TOKEN = "TELEGRAM_BOT_TOKEN_BURAYA"

translator = Translator()

async def translate(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_text = update.message.text

    try:
        detection = translator.detect(user_text)
        source_lang = detection.lang

        # Eğer İngilizce ise Türkçe'ye çevir
        if source_lang == "en":
            translated = translator.translate(user_text, src="en", dest="tr")
        else:
            translated = translator.translate(user_text, src="tr", dest="en")

        await update.message.reply_text(translated.text)

    except Exception as e:
        await update.message.reply_text("Çeviri sırasında hata oluştu.")

app = ApplicationBuilder().token(TOKEN).build()

app.add_handler(MessageHandler(filters.TEXT & ~filters.COMMAND, translate))

print("Bot çalışıyor...")
app.run_polling()




BAŞLATMA
python bot.py
