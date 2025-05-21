Welcome to the alif-cleaning-site- wiki!
body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  margin: 0; padding: 0;
  background: #eef6f6;
  color: #004d4d;
  line-height: 1.6;
}

header {
  background: #008080;
  color: white;
  padding: 25px 20px;
  text-align: center;
  box-shadow: 0 3px 8px rgba(0,0,0,0.1);
  position: sticky;
  top: 0;
  z-index: 1000;
}

nav ul {
  list-style: none;
  padding: 0;
  margin: 15px 0 0 0;
  display: flex;
  justify-content: center;
  gap: 25px;
}

nav ul li a {
  color: white;
  text-decoration: none;
  font-weight: 600;
  font-size: 16px;
  padding: 8px 15px;
  border-radius: 5px;
  transition: background 0.3s ease, transform 0.2s ease;
}

nav ul li a:hover,
nav ul li a:focus {
  background: #004d4d;
  box-shadow: 0 2px 5px rgba(0,0,0,0.2);
  outline: none;
  transform: scale(1.05);
}

.hero {
  display: flex;
  align-items: center;
  justify-content: space-around;
  padding: 50px 20px;
  background: white;
  flex-wrap: wrap;
  gap: 30px;
  animation: fadeInUp 1s ease forwards;
}

.hero-text {
  max-width: 520px;
}

.hero-text h1 {
  color: #006666;
  font-size: 42px;
  margin-bottom: 15px;
  animation: slideInLeft 1s ease forwards;
}

.hero-text p {
  font-size: 20px;
  color: #334d4d;
  margin-bottom: 25px;
  line-height: 1.5;
  animation: slideInLeft 1.2s ease forwards;
}

.hero-text button,
.book-btn {
  padding: 12px 25px;
  margin-right: 15px;
  background: #009999;
  color: white;
  border: none;
  cursor: pointer;
  border-radius: 6px;
  font-size: 17px;
  text-decoration: none;
  transition: background 0.3s ease, transform 0.2s ease;
}

.hero-text button:hover,
.hero-text button:focus,
.book-btn:hover,
.book-btn:focus {
  background: #007777;
  outline: none;
  transform: scale(1.05);
}

.hero-img img {
  max-width: 320px;
  border-radius: 15px;
  box-shadow: 0 6px 15px rgba(0,0,0,0.1);
  animation: fadeInRight 1s ease forwards;
}

.section {
  padding: 50px 20px;
  text-align: center;
  max-width: 1000px;
  margin: 0 auto;
  animation: fadeIn 1s ease forwards;
}

.section h2 {
  font-size: 34px;
  color: #007070;
  margin-bottom: 30px;
  font-weight: 700;
  letter-spacing: 1px;
}

.services {
  display: grid;
  grid-template-columns: repeat(auto-fit,minmax(220px,1fr));
  gap: 25px;
}

.service-box {
  background: #ccf1f1;
  padding: 25px;
  border-radius: 15px;
  box-shadow: 0 3px 10px rgba(0, 102, 102, 0.15);
  color: #004d4d;
  font-weight: 700;
  font-size: 18px;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
  cursor: default;
  user-select: none;
}

.service-box:hover,
.service-box:focus {
  transform: translateY(-7px);
  box-shadow: 0 10px 20px rgba(0, 102, 102, 0.3);
  outline: none;
}

.testimonials {
  background: #dff6f6;
  padding: 60px 20px;
}

.testimonial {
  max-width: 650px;
  margin: 30px auto;
  font-style: italic;
  font-size: 18px;
  color: #334d4d;
  line-height: 1.6;
  border-left: 5px solid #009999;
  padding-left: 20px;
}

#join .team-img img {
  max-width: 420px;
  border-radius: 20px;
  margin-top: 30px;
  box-shadow: 0 8px 18px rgba(0,0,0,0.12);
}

footer {
  background: #004d4d;
  color: white;
  text-align: center;
  padding: 30px 20px;
  font-size: 15px;
  letter-spacing: 0.03em;
  box-shadow: inset 0 3px 10px rgba(0,0,0,0.15);
}

.social-links a {
  color: white;
  margin: 0 15px;
  text-decoration: none;
  font-weight: 600;
  transition: color 0.3s ease;
}

.social-links a:hover,
.social-links a:focus {
  color: #00cccc;
  outline: none;
}

form {
  max-width: 520px;
  margin: 20px auto 0 auto;
  display: flex;
  flex-direction: column;
  gap: 18px;
}

input, textarea {
  padding: 15px;
  border: 2px solid #009999;
  border-radius: 8px;
  font-size: 16px;
  transition: border-color 0.3s ease, box-shadow 0.3s ease;
  resize: vertical;
}

input:focus, textarea:focus {
  outline: none;
  border-color: #007070;
  box-shadow: 0 0 8px #009999aa;
}

input[type="submit"] {
  background: #009999;
  color: white;
  border: none;
  font-weight: 700;
  cursor: pointer;
  border-radius: 10px;
  padding: 14px 0;
  font-size: 18px;
  transition: background 0.3s ease, transform 0.2s ease;
}

input[type="submit"]:hover,
input[type="submit"]:focus {
  background: #007070;
  outline: none;
  transform: scale(1.05);
}

.language-links {
  margin: 25px 0 40px;
  font-weight: 600;
  font-size: 17px;
  color: #006666;
}

.language-links a {
  margin: 0 12px;
  color: #006666;
  font-weight: 700;
  text-decoration: none;
  transition: color 0.3s ease;
}

.language-links a:hover,
.language-links a:focus {
  color: #009999;
  outline: none;
}

/* Animations */
@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(25px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes slideInLeft {
  from {
    opacity: 0;
    transform: translateX(-30px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

@keyframes fadeInRight {
  from {
    opacity: 0;
    transform: translateX(30px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

@keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

/* Responsive adjustments */
@media (max-width: 768px) {
  .hero {
    flex-direction: column;
    padding: 40px 15px;
  }

  .hero-text h1 {
    font-size: 30px;
  }

  nav ul {
    flex-direction: column;
    gap: 10px;
  }
}

