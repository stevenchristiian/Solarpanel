# Solar Rumah

Website pemantau sistem solar rumah (Deye 6,6 kW + baterai 14,3 kWh + 10 panel).

- Data diambil dari Deye Cloud tiap 5 menit dan disimpan di Supabase.
- Energi harian (panel, rumah, PLN, hemat) dihitung sendiri dari daya tiap 5 menit.
- Data hanya tampil dengan kunci akses (dibuka sekali lewat link `?k=...`).
