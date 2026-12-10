# tes
tes

<!doctype html>
<html lang="id">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <meta name="theme-color" content="#14101d" />
  <title>Pantau PI</title>
  <style>
    :root {
      --bg: #14101d; --card: #1e182b; --border: #312847;
      --text: #f7f5fa; --muted: #b8b0c8; --accent: #7b4ce2; --gold: #f4b740;
    }
    body {
      font-family: system-ui, sans-serif; max-width: 420px; margin: 0 auto;
      padding: 20px 16px 28px; background: var(--bg); color: var(--text);
    }
    .top { display: flex; justify-content: space-between; align-items: center; margin-bottom: 14px; }
    .card {
      background: var(--card); border: 1px solid var(--border);
      border-radius: 14px; padding: 16px; margin-bottom: 12px;
    }
    .hero { border-top: 3px solid var(--accent); text-align: center; padding: 22px 16px; }
    .big { font-size: 40px; font-weight: 700; margin: 6px 0; font-variant-numeric: tabular-nums; }
    .row { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
    strong { font-size: 22px; display: block; margin-top: 4px; font-variant-numeric: tabular-nums; }
    input {
      width: 100%; font-size: 18px; padding: 10px 12px; box-sizing: border-box;
      margin-top: 6px; border-radius: 10px; border: 1px solid var(--border);
      background: var(--bg); color: var(--text);
    }
    small { color: var(--muted); display: block; }
    #updated { color: var(--gold); font-variant-numeric: tabular-nums; }
    #hasil { margin-top: 10px; font-variant-numeric: tabular-nums; }
    .foot { text-align: center; margin-top: 8px; }
  </style>
</head>
<body>
  <div class="top">
    <b>PI / IDR</b>
    <small id="updated">Memuat...</small>
  </div>

  <div class="card hero">
    <small>Harga gunakan</small>
    <div class="big" id="gunakan">-</div>
    <small id="spread">Acuan tengah</small>
  </div>

  <div class="row">
    <div class="card"><small>Harga beli</small><strong id="beli">-</strong></div>
    <div class="card"><small>Harga jual</small><strong id="jual">-</strong></div>
  </div>

  <div class="card">
    <small>Jumlah PI</small>
    <input id="pi" type="number" value="10" min="0" step="any" />
    <small id="hasil">-</small>
  </div>

  <small class="foot">Patokan hitung komunitas · Bukan kurs resmi</small>

  <script>
    const CSV_URL = "PASTE_URL_CSV_KAMU";
    const rp = (n) => "Rp" + Math.round(n).toLocaleString("id-ID");
    let data = { harga_gunakan: 0, spread_persen: 0, harga_beli: 0, harga_jual: 0, updated_at: "" };

    function render() {
      const q = Math.max(0, Number(document.getElementById("pi").value) || 0);
      document.getElementById("gunakan").textContent = rp(data.harga_gunakan);
      document.getElementById("beli").textContent = rp(data.harga_beli);
      document.getElementById("jual").textContent = rp(data.harga_jual);
      document.getElementById("spread").textContent = `Acuan tengah · spread ±${data.spread_persen || 0}%`;
      document.getElementById("updated").textContent = "● " + (data.updated_at || "-");
      document.getElementById("hasil").textContent =
        `Beli ${rp(q * data.harga_beli)} · Gunakan ${rp(q * data.harga_gunakan)} · Jual ${rp(q * data.harga_jual)}`;
    }

    async function load() {
      const text = await (await fetch(CSV_URL, { cache: "no-store" })).text();
      for (const line of text.trim().split(/\r?\n/)) {
        const i = line.indexOf(",");
        if (i === -1) continue;
        const k = line.slice(0, i).trim();
        const v = line.slice(i + 1).trim().replace(/^"|"$/g, "");
        data[k] = k === "updated_at" ? v : Number(v);
      }
      render();
    }

    document.getElementById("pi").addEventListener("input", render);
    load().catch(() => { document.getElementById("updated").textContent = "Gagal memuat"; });
  </script>
</body>
</html>
