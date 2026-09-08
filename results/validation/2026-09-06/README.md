# Provjere obrade zvuka i host alata

Provjere od 6. septembra 2026. koriste sačuvanu verziju firmwarea i host alata.

- [Host testovi](host_tests.txt) i [provjera UART šeme](schema.txt).
- [Uticaj pojačanja na PSD obilježja](gain_probe.json). Provjera koristi sintetički širokopojasni šum. Parametri i rezultati su u JSON fajlu.

Iz korijena repozitorijuma pokrenuti provjeru pojačanja:

```powershell
python pc/tools/probe_psd_gain.py --output results/validation/ponovljena_provjera_psd.json
```
