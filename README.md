# Calvin_Region
Tugas Sesi 1 HTML
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CV - Calvin Bagaskara</title>
    <style>
        body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; line-height: 1.6; color: #333; max-width: 800px; margin: 0 auto; padding: 20px; background-color: #f4f4f4; }
        .card { background: white; padding: 30px; border-radius: 15px; box-shadow: 0 4px 15px rgba(0,0,0,0.1); }
        .header { text-align: center; border-bottom: 2px solid #e74c3c; padding-bottom: 20px; }
        .foto-profil { width: 150px; height: 200px; object-fit: cover; border-radius: 10px; border: 3px solid #e74c3c; margin-bottom: 10px; }
        h1 { margin: 10px 0 5px 0; color: #2c3e50; }
        .info-kontak { font-size: 0.9em; color: #666; margin-bottom: 20px; }
        h3 { color: #e74c3c; border-left: 4px solid #e74c3c; padding-left: 10px; margin-top: 25px; }
        ul { padding-left: 20px; }
        .grid { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; }
        @media (max-width: 600px) { .grid { grid-template-columns: 1fr; } }
    </style>
</head>
<body>

<div class="card">
    <div class="header">
        <img src="foto-profil.jpg" alt="Foto Calvin Bagaskara" class="foto-profil">
        <h1>Calvin Bagaskara</h1>
        <p class="info-kontak">
            Lahir: 27 September 2007 | 📍 Rancamanyar <br>
            📞 085119908697 | 📸 @vynn_2high
        </p>
    </div>

    <h3>Tentang Saya</h3>
    <p>Saya adalah pribadi yang disiplin dan dapat bekerja dengan baik dalam tim maupun individu. Saya memiliki semangat belajar yang tinggi dan siap berkontribusi secara maksimal.</p>

    <div class="grid">
        <div>
            <h3>Pendidikan</h3>
            <ul>
                <li><strong>SD</strong> (Lulus 2019)</li>
                <li><strong>SMP</strong> (Lulus 2023)</li>
                <li><strong>SMA</strong> (Lulus 2026)</li>
            </ul>
        </div>
        <div>
            <h3>Keahlian & Bahasa</h3>
            <ul>
                <li>Berkomunikasi Dengan Baik</li>
                <li>Bahasa Indonesia & Sunda</li>
                <li>Adaptasi Cepat</li>
            </ul>
        </div>
    </div>

    <div class="grid">
        <div>
            <h3>Pengalaman Kerja</h3>
            <ul>
                <li>Bekerja di Pabrik Baso</li>
            </ul>
        </div>
        <div>
            <h3>Hobby</h3>
            <ul>
                <li>Bermain Game</li>
            </ul>
        </div>
    </div>
</div>

</body>
</html>