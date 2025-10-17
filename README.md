# Ankan
I want to show the world who I am and what I do for living, what my expertise are, what I know, how I see the world &amp; to learn many Many things I am starting this.
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Kazi Deloar Hasan - Personal Website</title>
<style>
    @import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700&family=Roboto&display=swap');

    * {
        margin: 0;
        padding: 0;
        box-sizing: border-box;
    }

    body {
        font-family: 'Roboto', sans-serif;
        background: linear-gradient(to right, #fceabb, #f8b500);
        color: #333;
        overflow-x: hidden;
    }

    .container {
        width: 90%;
        max-width: 900px;
        margin: 0 auto;
        padding: 50px 0;
        text-align: center;
    }

    h1 {
        font-family: 'Playfair Display', serif;
        font-size: 2.5rem;
        margin-bottom: 20px;
        animation: fadeInDown 2s ease forwards;
        opacity: 0;
    }

    h2 {
        font-size: 1.5rem;
        margin-bottom: 30px;
        animation: fadeInUp 2s ease forwards;
        opacity: 0;
    }

    p {
        font-size: 1.1rem;
        line-height: 1.8;
        margin-bottom: 25px;
        animation: fadeIn 3s ease forwards;
        opacity: 0;
    }

    .poem {
        font-style: italic;
        margin: 30px 0;
        background: rgba(255,255,255,0.6);
        padding: 20px;
        border-radius: 10px;
        animation: fadeIn 4s ease forwards;
        opacity: 0;
    }

    .photos {
        display: flex;
        justify-content: center;
        flex-wrap: wrap;
        gap: 20px;
        margin: 40px 0;
    }

    .photos img {
        width: 200px;
        height: 200px;
        object-fit: cover;
        border-radius: 15px;
        border: 3px solid #fff;
        box-shadow: 0 10px 20px rgba(0,0,0,0.2);
        transition: transform 0.5s;
    }

    .photos img:hover {
        transform: scale(1.1);
    }

    .footer {
        font-size: 1.2rem;
        font-weight: bold;
        margin-top: 50px;
        animation: fadeInUp 2s ease forwards;
        opacity: 0;
    }

    /* Animations */
    @keyframes fadeInDown {
        from { opacity: 0; transform: translateY(-50px);}
        to { opacity: 1; transform: translateY(0);}
    }

    @keyframes fadeInUp {
        from { opacity: 0; transform: translateY(50px);}
        to { opacity: 1; transform: translateY(0);}
    }

    @keyframes fadeIn {
        from { opacity: 0; }
        to { opacity: 1; }
    }
</style>
</head>
<body>

<div class="container">
    <h1>Welcome Everyone By Your Favourite Kazi Deloar Hasan</h1>
    <h2>I'm a NEET 2027 Aspirant, Oxisome Student</h2>
    <p>I study at <strong>Bahiri Brajasundari High School</strong>.  
       My Family: Father - <strong>Kazi Hemanta Islam (Bapi)</strong>, Mother - <strong>Dilruba Begum</strong>, Sister - <strong>Diya Kazi</strong>, Brother-in-law - <strong>Tushar</strong>.</p>
    
    <p>I love making people laugh, writing poems, and sharing emotions through words.  
       I have faced many failures in studies but have always bounced back — that is the essence of life.</p>

    <div class="poem">
        দুই এগারো বাজবে আবার পড়বে আমায় মনে<br>
        দেখবে তুমি চোখটি খুলে এই পৃথিবীর কোণে<br>
        দেখবে আমি তারার দেশে, হারিয়ে গেছি ভিড়ে<br>
        পুরানো কথা পড়বে মনে হয়তো ধীরে ধীরে<br>
        পড়বে তোমার পায়ের কাছে আমার লেখা চিঠি<br>
        বাজবে তোমার কর্নে ওগো আমার গাওয়া গীতি<br>
        হয়তো মনে থাকবে না আর আমার বলা কথা<br>
        তবুও যেন থেকে যাবে আমার দেওয়া ব্যথা<br>
        বলবে সবাই ওই যে ছিল প্রেম বাঁধানো কবি<br>
        মরে গিয়েও রয়েছে কেন তোর কাছে তার ছবি<br>
        মাথায় তোমার থাকবে শুধু আমার উপস্থিতি<br>
        বুঝেও যেন বুঝবে না কেউ তোমার পরিস্থিতি
    </div>

    <div class="photos">
        <!-- Replace src with your photo file paths -->
        <img src="photo1.jpg" alt="Ankan Photo 1">
        <img src="photo2.jpg" alt="Ankan Photo 2">
        <img src="photo3.jpg" alt="Ankan Photo 3">
    </div>

    <div class="footer">
        Zindagi Ke Aant Mein Sab Thik Ho Jata Hai<br>
        Aur Agar Thik Na Ho To Wo Aant Nahi<br>
        Picture Abhi Baaki Hai Mere Dost 🫶💖
    </div>
</div>

</body>
</html>
