<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Dom Veka — Современные дома в ЛО и СПб</title>
  <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600&display=swap" rel="stylesheet">
  <link rel="icon" href="https://upload.wikimedia.org/wikipedia/commons/thumb/3/3a/Home-icon.svg/1024px-Home-icon.svg.png" type="image/png">
  <meta name="description" content="Dom Veka — строительство современных домов в Ленинградской области и Санкт-Петербурге. Индивидуальные проекты, высокое качество, разумные цены.">
  <meta name="keywords" content="строительство домов, Ленинградская область, СПб, современные дома, Dom Veka">
  <meta name="author" content="Dom Veka">
  <style>
    body {
      margin: 0;
      font-family: 'Montserrat', sans-serif;
      background: #fff;
      color: #000;
      line-height: 1.6;
    }
    header {
      background: #000;
      color: #fff;
      text-align: center;
      padding: 40px 20px;
    }
    header img {
      height: 60px;
      margin-bottom: 10px;
    }
    nav {
      background: #fff;
      border-bottom: 1px solid #ddd;
    }
    nav ul {
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      list-style: none;
      margin: 0;
      padding: 10px;
    }
    nav ul li {
      margin: 0 15px;
    }
    nav ul li a {
      text-decoration: none;
      color: #000;
      font-weight: 600;
    }
    nav ul li a:hover {
      color: #555;
    }
    section {
      padding: 40px 20px;
      max-width: 1000px;
      margin: auto;
    }
    h2 {
      font-size: 1.8em;
      margin-bottom: 20px;
    }
    .gallery {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 20px;
    }
    .gallery img {
      width: 100%;
      border-radius: 8px;
      object-fit: cover;
      box-shadow: 0 2px 6px rgba(0,0,0,0.2);
      transition: transform 0.3s ease;
    }
    .gallery img:hover {
      transform: scale(1.02);
    }
    input, textarea, select {
      width: 100%;
      padding: 10px;
      margin-top: 10px;
      margin-bottom: 20px;
      border: 1px solid #ccc;
      border-radius: 4px;
      font-family: inherit;
      font-size: 1em;
    }
    input[type="submit"] {
      background: #000;
      color: #fff;
      border: none;
      cursor: pointer;
      transition: background 0.3s ease;
    }
    input[type="submit"]:hover {
      background: #333;
    }
    #price {
      font-weight: bold;
    }
    iframe {
      border: none;
      border-radius: 8px;
      width: 100%;
      height: 300px;
    }
    footer {
      background: #000;
      color: #fff;
      text-align: center;
      padding: 30px 20px;
      margin-top: 40px;
    }
    .fade-in {
      opacity: 0;
      transform: translateY(20px);
      animation: fadeIn 1s ease-out forwards;
    }
    @keyframes fadeIn {
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }
    @media (max-width: 600px) {
      header h1 {
        font-size: 1.5em;
      }
      nav ul {
        flex-direction: column
