<!DOCTYPE html>
<html>
<head>
    <title>Jam Digital</title>
    <style>
        body {
            background-color: rgba(42, 39, 209, 0.425);
            text-align: center;
            font-family: Arial;
            margin-top: 100px;
        }

        #jam {
            font-size: 70px;
            font-weight: bold;
        }

        #countdown {
            font-size: 40px;
            margin-top: 10px;
            font-weight: bold;
            font-family: Arial, Helvetica, sans-serif;
            color: whitesmoke;
        }

        @keyframes kedip {
            0% { opacity: 1; }
            60% { opacity: 0; }
            100% { opacity: 1; }
        }

        .kedip {
            animation: kedip 1s infinite;
        }
    </style>
</head>
<body>

    <h1 class="kedip">WAKTU SAAT INI</h1>
    <div id="jam"></div>

    <!-- PINDAH KE SINI -->
    <h3>Pulang jam Lima Sore ini</h3>
    <div id="countdown"></div>

    <script>
    let sudahNotif = false; // supaya tidak muncul berulang

    function hitungMundur() {
        const sekarang = new Date();

        const target = new Date();
        target.setHours(17, 0, 0, 0);

        if (sekarang > target) {
            target.setDate(target.getDate() + 1);
            sudahNotif = false; // reset untuk besok
        }

        const selisih = target - sekarang;

        const jam = Math.floor((selisih / (1000 * 60 * 60)) % 24);
        const menit = Math.floor((selisih / (1000 * 60)) % 60);
        const detik = Math.floor((selisih / 1000) % 60);

        document.getElementById("countdown").innerHTML =
            jam + " jam " + menit + " menit " + detik + " detik";

        // 🔔 NOTIF SAAT JAM 17:00
        if (jam === 0 && menit === 0 && detik === 0 && !sudahNotif) {
            alert("SAATNYA PULANG!");
            sudahNotif = true;
        }
    }

    setInterval(hitungMundur, 1000);
</script>

</body>
</html>
