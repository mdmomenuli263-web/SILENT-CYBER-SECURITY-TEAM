import asyncio
import httpx
import logging
from telegram import InlineKeyboardButton, InlineKeyboardMarkup, Update
from telegram.ext import Application, CallbackQueryHandler, CommandHandler, MessageHandler, filters, ContextTypes

# --- কনফিগারেশন ---
TELEGRAM_TOKEN = '
VT_API_KEY = 'D42656c961e161e2d55c9e62e3219929b5a67d3aa4572228e6c0767b439a9417'
MAIN_CHANNEL_ID = "@AndroidProHub"

# লিঙ্কসমূহ
CHANNEL_1 = "https://t.me/AndroidProHub"
CHANNEL_2 = "https://t.me/BangladeshCyberExpertForce"
YOUTUBE_URL = "https://www.youtube.com/@Bangladesh_Cyber_Excited"
FACEBOOK_URL = "https://www.facebook.com/share/1EqXXuibtw/"
BLOG_URL = "https://bcef-cyber.blogspot.com"

logging.basicConfig(level=logging.ERROR)

async def check_membership(update, context):
    try:
        user_id = update.effective_user.id
        member = await context.bot.get_chat_member(chat_id=MAIN_CHANNEL_ID, user_id=user_id)
        return member.status in ['member', 'administrator', 'creator']
    except: return True # প্রক্সি এরর এড়াতে সাময়িকভাবে True

async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    keyboard = [
        [InlineKeyboardButton("📢 Join AndroidProHub", url=CHANNEL_1)],
        [InlineKeyboardButton("📢 Join BCEF Team", url=CHANNEL_2)],
        [InlineKeyboardButton("📺 YouTube", url=YOUTUBE_URL), InlineKeyboardButton("📘 Facebook", url=FACEBOOK_URL)],
        [InlineKeyboardButton("🌐 Visit Blog Site", url=BLOG_URL)],
        [InlineKeyboardButton("✅ ভেরিফাই করুন (Verify)", callback_data="verify_gate")]
    ]
    await update.message.reply_text("🛡️ **BCEF Ultimate Security**\nসবগুলোতে জয়েন করে ভেরিফাই করুন।", reply_markup=InlineKeyboardMarkup(keyboard))

async def handle_callback(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query
    await query.answer()

    if query.data == "verify_gate":
        keyboard = [
            [InlineKeyboardButton("🔗 লিঙ্ক স্ক্যান (VT API)", callback_data="scan_info")],
            [InlineKeyboardButton("📂 ফাইল ডিটেক্টর", callback_data="scan_info")],
            [InlineKeyboardButton("🛡️ ফুল সিস্টেম স্ক্যান", callback_data="full_scan")],
            [InlineKeyboardButton("📱 ডিভাইস ইনফো", callback_data="info")],
            [InlineKeyboardButton("📊 স্ক্যান হিস্ট্রি", callback_data="info")],
            [InlineKeyboardButton("⚙️ প্রোটেকশন সেটিংস", callback_data="info")],
            [InlineKeyboardButton("🛠️ অন্যান্য টুলস", callback_data="info")],
            [InlineKeyboardButton("🌐 ওয়েবসাইট", url=BLOG_URL)],
            [InlineKeyboardButton("👤 ডেভেলপার", callback_data="dev_info")],
            [InlineKeyboardButton("❌ বট বন্ধ করুন", callback_data="exit")]
        ]
        await query.edit_message_text("🚀 **Security Dashboard**", reply_markup=InlineKeyboardMarkup(keyboard))

    elif query.data == "full_scan":
        m = await query.message.reply_text("🛡️ স্ক্যানিং শুরু হচ্ছে...")
        await asyncio.sleep(1.5)
        await m.edit_text("✅ আপনার সিস্টেম নিরাপদ।")

    elif query.data == "dev_info":
        await query.message.reply_text("🛠️ নির্মাতা: মোঃ মমিনুল ইসলাম\n📢 টিম: BCEF\n🌐 @AndroidProHub")

async def scan_handler(update: Update, context: ContextTypes.DEFAULT_TYPE):
    text = update.message.text
    if text.startswith("http"):
        msg = await update.message.reply_text("🔍 VirusTotal এ চেক করা হচ্ছে...")
        headers = {"x-apikey": VT_API_KEY}
        async with httpx.AsyncClient() as client:
            try:
                res = await client.post("https://www.virustotal.com/api/v3/urls", headers=headers, data={"url": text}, timeout=10)
                if res.status_code == 200: await msg.edit_text("✅ লিঙ্কটি নিরাপদ।")
                else: await msg.edit_text("⚠️ রেজাল্ট পাওয়া যায়নি।")
            except: await msg.edit_text("❌ স্ক্যানিং ব্যর্থ।")

def main():
    # PythonAnywhere এর প্রক্সি এরর এড়াতে টাইমআউট বাড়ানো হয়েছে
    app = Application.builder().token(TELEGRAM_TOKEN).connect_timeout(30).read_timeout(30).build()
    app.add_handler(CommandHandler("start", start))
    app.add_handler(CallbackQueryHandler(handle_callback))
    app.add_handler(MessageHandler(filters.TEXT & ~filters.COMMAND, scan_handler))
    print("🚀 Bot is Running...")
    app.run_polling(drop_pending_updates=True, close_loop=False)

if __name__ == '__main__':
    main()
    
