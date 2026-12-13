# Device checklist

Use these notes as orientation only. Always confirm the exact model on the manufacturer's current support page and cite it.

## 1. General support (orientation — verify)

| Brand | Usually supports eSIM | Common exceptions to check |
|---|---|---|
| Apple iPhone | iPhone XS / XR (2018) and newer | Models sold in mainland China (and many Hong Kong/Macau models) use two physical SIMs instead of eSIM. Recent US models and some newer models elsewhere are eSIM-only. |
| Apple iPad | Cellular iPads from roughly 2018 on | Wi-Fi-only iPads have no cellular radio at all. |
| Samsung Galaxy | Flagship S and Z series from roughly 2020 on; some newer A series | Support varies by regional and carrier variant; some variants of the same model lack eSIM. |
| Google Pixel | Pixel 3 and newer | Some early models sold in certain countries or via certain carriers lack eSIM. |
| Others (Motorola, Xiaomi, OPPO, Huawei, etc.) | Selected models only | Check per model and region; many mid-range models lack eSIM. |
| Smartwatches | Cellular watches use carrier-specific eSIM | Travel data eSIMs generally cannot be installed on watches. |

## 2. On-device checks

**Does it support eSIM?**
- iPhone: Settings → General → About. If an **EID** is listed (under "Digital SIM" / "Available SIM"), the phone supports eSIM. Settings → Mobile Data (Cellular) should show **Add eSIM**.
- Android: dial `*#06#` — if an **EID** appears, eSIM is supported. Or look for "Add eSIM" / "Download SIM" in SIM settings (Samsung: Settings → Connections → SIM manager; Pixel: Settings → Network & internet → SIMs).

**Is it carrier-locked?**
- iPhone: Settings → General → About → **Carrier Lock** should read "No SIM restrictions".
- Android: no universal menu. Try a SIM from another carrier, or ask the original carrier. Phones bought on contract or financing are most often locked.

## 3. Installation steps

**iPhone (iOS)**
1. Connect to stable Wi-Fi.
2. Settings → Mobile Data (Cellular) → Add eSIM → Use QR Code (or tap the provider's install link / use the provider's app; or "Enter details manually" with SM-DP+ address and activation code).
3. Label the new line (e.g. "Travel"). Keep the home line for calls/SMS if wanted.
4. Set **Mobile Data** to the travel line; turn **Data Roaming** on for the travel line only.
5. Turn off "Allow Mobile Data Switching" if you do not want the home line used for data.

**Android**
1. Connect to stable Wi-Fi.
2. Samsung: Settings → Connections → SIM manager → Add eSIM → Scan QR code. Pixel: Settings → Network & internet → SIMs → + / Download a SIM instead. Other brands: look for "SIM manager" or "Mobile network".
3. Turn the travel eSIM on, set it as the mobile-data SIM, enable roaming for it only.
4. Keep roaming off on the home SIM.

**Universal tips**
- Install before departure; most travel eSIMs can be installed only once — never delete an installed eSIM you still need.
- Check when validity starts (first connection in the destination vs install time).
- Keep the QR code/activation details until the trip is over.

## 4. Troubleshooting (in order)

1. Is the plan for the country you are in, and is it active/not expired? (Check the provider app.)
2. Travel eSIM turned on and selected as the mobile-data line?
3. **Data roaming ON** for the travel eSIM?
4. Toggle Airplane mode on and off; then restart the phone.
5. Network selection: switch from automatic to manual and pick one of the partner networks the provider lists.
6. Network mode: try 4G/LTE instead of 5G/Auto.
7. APN: if the provider specifies an APN, check it is set exactly (Android: Mobile network → Access Point Names; iPhone: Mobile Data → [line] → Mobile Data Network).
8. Turn off VPN and any data-saving mode temporarily.
9. Still nothing: contact the provider's support with EID, ICCID, plan name, purchase time and a screenshot of the network settings. Avoid "Reset network settings" unless the provider asks — on some devices it can remove eSIM profiles.
