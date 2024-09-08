<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Services informatiques professionnels - Dépannage, maintenance, et développement de logiciels.">
    <title>Mon Site Informatique</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <header>
        <h1>Bienvenue sur Mon Site Informatique</h1>
        <nav>
            <ul>
                <li><a href="#services">Services</a></li>
                <li><a href="#about">À propos</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
    </header>
    
    <section id="services">
        <h2>Nos Services</h2>
        <div class="service">
            <h3>Réparation d'ordinateurs</h3>
            <p>Nous réparons et entretenons vos ordinateurs, qu'il s'agisse de matériel ou de logiciel.</p>
        </div>
        <div class="service">
            <h3>Développement de logiciels</h3>
            <p>Conception de logiciels adaptés à vos besoins professionnels.</p>
        </div>
    </section>
    
    <section id="about">
        <h2>À propos</h2>
        <p>Nous sommes une équipe de professionnels spécialisés dans le domaine informatique depuis plus de 10 ans.</p>
    </section>
    
    <section id="contact">
        <h2>Contactez-nous</h2>
        <form action="submit_form.php" method="POST">
            <label for="name">Nom :</label>
            <input type="text" id="name" name="name" required>
            
            <label for="email">Email :</label>
            <input type="email" id="email" name="email" required>
            
            <label for="message">Message :</label>
            <textarea id="message" name="message" required></textarea>
            
            <button type="submit">Envoyer</button>
        </form>
    </section>
    
    <footer>
        <p>&copy; 2024 Mon Site Informatique. Tous droits réservés.</p>
    </footer>
</body>
</html>
body {
    font-family: Arial, sans-serif;
    margin: 0;
    padding: 0;
    background-color: #f4f4f4;
}

header {
    background-color: #333;
    color: #fff;
    padding: 1em;
    text-align: center;
}

nav ul {
    list-style-type: none;
    padding: 0;
}

nav ul li {
    display: inline;
    margin: 0 10px;
}

nav ul li a {
    color: white;
    text-decoration: none;
}

section {
    padding: 20px;
    margin: 20px;
}

h2 {
    color: #333;
}

.service {
    background-color: #fff;
    border: 1px solid #ddd;
    padding: 15px;
    margin-bottom: 20px;
}

form {
    background-color: #fff;
    padding: 20px;
    border: 1px solid #ddd;
}

label {
    display: block;
    margin-bottom: 10px;
}

input, textarea {
    width: 100%;
    padding: 10px;
    margin-bottom: 20px;
    border: 1px solid #ddd;
}

button {
    padding: 10px 15px;
    background-color: #333;
    color: #fff;
    border: none;
}
document.querySelector('form').addEventListener('submit', function(e) {
    e.preventDefault();
    alert('Merci pour votre message, nous vous contacterons bientôt.');
});
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Quantumfix - Experts en réparation et développement informatique">
    <title>Quantumfix - Solutions Informatiques</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <header>
        <h1>Quantumfix</h1>
        <nav>
            <ul>
                <li><a href="#services">Services</a></li>
                <li><a href="#about">À propos</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
    </header>

    <section id="hero">
        <h2>Réparation et Développement Informatique de Haute Qualité</h2>
        <p>Des solutions sur mesure pour vos besoins informatiques professionnels et personnels.</p>
        <a href="#services" class="btn">Nos Services</a>
    </section>

    <section id="services">
        <h2>Nos Services</h2>
        <div class="service">
            <h3>Réparation et Maintenance</h3>
            <p>Des réparations rapides et fiables pour vos appareils informatiques.</p>
        </div>
        <div class="service">
            <h3>Développement Logiciel</h3>
            <p>Création de logiciels personnalisés pour répondre à vos besoins.</p>
        </div>
        <div class="service">
            <h3>Support et Assistance</h3>
            <p>Support technique 24/7 pour résoudre vos problèmes informatiques.</p>
        </div>
    </section>

    <section id="about">
        <h2>À propos de Quantumfix</h2>
        <p>Quantumfix est une entreprise avec plus de 15 ans d'expérience dans la fourniture de services informatiques de haute qualité. Nous croyons en l'innovation et la fiabilité pour garantir que vos systèmes informatiques fonctionnent toujours à leur meilleur potentiel.</p>
    </section>

    <section id="contact">
        <h2>Contactez-nous</h2>
        <form action="submit_form.php" method="POST">
            <label for="name">Nom :</label>
            <input type="text" id="name" name="name" required>
            
            <label for="email">Email :</label>
            <input type="email" id="email" name="email" required>
            
            <label for="message">Message :</label>
            <textarea id="message" name="message" required></textarea>
            
            <button type="submit">Envoyer</button>
        </form>
    </section>

    <footer>
        <p>&copy; 2024 Quantumfix. Tous droits réservés.</p>
    </footer>
</body>
</html>
body {
    font-family: 'Arial', sans-serif;
    margin: 0;
    padding: 0;
    background-color: #f0f0f0;
}

header {
    background-color: #2c3e50;
    color: white;
    padding: 15px;
    text-align: center;
}

nav ul {
    list-style: none;
    padding: 0;
}

nav ul li {
    display: inline;
    margin: 0 15px;
}

nav ul li a {
    color: white;
    text-decoration: none;
    font-weight: bold;
}

#hero {
    background-color: #3498db;
    color: white;
    padding: 50px 20px;
    text-align: center;
}

#hero h2 {
    font-size: 2.5em;
    margin-bottom: 20px;
}

.btn {
    padding: 10px 20px;
    background-color: #e74c3c;
    color: white;
    text-decoration: none;
    border-radius: 5px;
}

section {
    padding: 50px 20px;
}

h2 {
    text-align: center;
    color: #2c3e50;
}

.service {
    background-color: white;
    padding: 20px;
    margin: 20px 0;
    border-radius: 5px;
    box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
}

form {
    max-width: 600px;
    margin: 0 auto;
    background-color: white;
    padding: 20px;
    border-radius: 5px;
    box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
}

input, textarea {
    width: 100%;
    padding: 10px;
    margin: 10px 0;
    border-radius: 5px;
    border: 1px solid #ccc;
}

button {
    padding: 10px 15px;
    background-color: #3498db;
    color: white;
    border: none;
    border-radius: 5px;
    cursor: pointer;
}

footer {
    background-color: #2c3e50;
    color: white;
    text-align: center;
    padding: 15px 0;
}document.querySelector('form').addEventListener('submit', function(e) {
    e.preventDefault(); // Empêche l'envoi du formulaire pour démonstration
    alert('Merci pour votre message, nous vous contacterons sous peu !');
});
