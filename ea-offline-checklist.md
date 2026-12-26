# EA OFFLINE? Process DOWN: MetaTrader 5 — 10-Point Check

When your EA stops and the log says `Process DOWN: MetaTrader 5`, check in this order. Read-only first; change things last.

1. **Terminal process.** `Get-Process terminal64 -ErrorAction SilentlyContinue` — running? If not, note the time it vanished.
2. **VPS session / logon.** Is anyone logged on (`quser`)? A disconnected or logged-off session can stop a GUI terminal. Confirm auto-logon or a persistent session.
3. **Task Scheduler.** Is the start/watchdog task Enabled, "Run only when user is logged on" set correctly, and Last Run Result `0x0`?
4. **Network.** `Test-NetConnection <broker-host> -Port <port>` and a DNS lookup. Packet loss or DNS failure looks like "EA offline" too.
5. **Broker connection.** Bottom-right of MT5: bars or "No connection"? Wrong server, expired password, or a broker maintenance window?
6. **Logs.** MT5 `Experts` and `Journal` tabs (and `MQL5\Logs`). Look for the last line before the stop: crash, "authorization failed", "AutoTrading disabled".
7. **AutoTrading and EA flags.** Global AutoTrading button on, EA "Allow Algo Trading" ticked, EA still attached to the chart (smiley face, not a frown).
8. **Resources.** Free disk (`Get-PSDrive C`), RAM and CPU. A full disk or memory pressure kills terminals quietly.
9. **Windows events.** Event Viewer → Application/System around the stop time: forced update reboot, `Application Error`, power or Hyper-V host events.
10. **Alerts.** Do you hear about it in under 5 minutes? Add a watchdog that checks the process and sends a Telegram alert. Test it in `-DryRun` first, then enable it.

**Honest limits:** this is an infrastructure checklist, not financial advice. It does not guarantee uptime or profit. Test on a demo account first.

**Want the watchdog script and more checklists like this?** Subscribe to **BotOps Lab** on YouTube (@BotOpsLab). Files: see the zip in this repository (README).

