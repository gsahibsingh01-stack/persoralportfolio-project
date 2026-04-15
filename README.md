# persoralportfolio-project
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My Portfolio</title>

 
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;500;700&display=swap" rel="stylesheet">

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Poppins', sans-serif;
    }

    body {
      background: linear-gradient(135deg, #667eea, #764ba2);
      color: #333;
    }

    header {
      text-align: center;
      padding: 40px;
      color: white;
      animation: fadeIn 1.5s ease-in;
    }

    header h1 {
      font-size: 40px;
    }

    nav {
      display: flex;
      justify-content: center;
      gap: 20px;
      padding: 15px;
      background: rgba(0,0,0,0.3);
      backdrop-filter: blur(10px);
    }

    nav a {
      color: white;
      text-decoration: none;
      font-weight: 500;
      transition: 0.3s;
    }

    nav a:hover {
      color: yellow;
      transform: scale(1.1);
    }

    .container {
      width: 80%;
      margin: 20px auto;
      background: white;
      padding: 25px;
      border-radius: 15px;
      box-shadow: 0 10px 25px rgba(0,0,0,0.2);
      opacity: 0;
      transform: translateY(50px);
      transition: all 0.8s ease;
    }

    .container.show {
      opacity: 1;
      transform: translateY(0);
    }

    h2 {
      margin-bottom: 10px;
      color: #764ba2;
    }

    ul {
      padding-left: 20px;
    }

    li {
      margin: 8px 0;
      transition: 0.3s;
    }

    li:hover {
      color: #764ba2;
      transform: translateX(10px);
    }

    input, textarea {
      width: 100%;
      padding: 10px;
      margin: 8px 0;
      border-radius: 8px;
      border: 1px solid #ccc;
    }

    button {
      padding: 10px 20px;
      background: #764ba2;
      color: white;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      transition: 0.3s;
    }

    button:hover {
      background: #5a3d91;
      transform: scale(1.05);
    }

    footer {
      text-align: center;
      padding: 15px;
      color: white;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(-20px); }
      to { opacity: 1; transform: translateY(0); }
    }
  </style>
</head>
<body>

<header>
  <h1>Gursahib Singh</h1>
  <p>Web Developer | BCA Student</p>
</header>

<nav>
  <a href="#about">About</a>
  <a href="#skills">Skills</a>
  <a href="#projects">Projects</a>
  <a href="#contact">Contact</a>
</nav>

<div class="container" id="about">
  <h2>About Me</h2>
  <p>I am a passionate BCA student learning modern web development and building creative websites.</p>
</div>

<div class="container" id="skills">
  <h2>My Skills</h2>
  <ul>
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
    <li>C Programming</li>
  </ul>
</div>

<div class="container" id="projects">
  <h2>My Projects</h2>
  <ul>
    <li>Portfolio Website</li>
    <li>Student Management System</li>
    <li>Quiz App</li>
  </ul>
</div>

<div class="container" id="contact">
  <h2>Contact Me</h2>
  <form onsubmit="return validateForm()">
    <input type="text" id="name" placeholder="Your Name" required>
    <input type="email" id="email" placeholder="Your Email" required>
    <textarea id="message" placeholder="Your Message" required></textarea>
    <button type="submit">Send</button>
  </form>
</div>

<footer>
  <p>© 2026 Gursahib Portfolio</p>
</footer>

<script>
function validateForm() {
  let name = document.getElementById("name").value;
  let email = document.getElementById("email").value;
  let message = document.getElementById("message").value;

  if(name === "" || email === "" || message === "") {
    alert("All fields are required!");
    return false;
  }
  alert("Form submitted successfully!");
  return true;
}


const containers = document.querySelectorAll('.container');
window.addEventListener('scroll', () => {
  containers.forEach(box => {
    const top = box.getBoundingClientRect().top;
    if(top < window.innerHeight - 50) {
      box.classList.add('show');
    }
  });
});
</script>

</body>
</html>
