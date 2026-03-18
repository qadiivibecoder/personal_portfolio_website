<!DOCTYPE html>  
<html lang="en">  
<head>  
  <meta charset="UTF-8" />  
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />  
  <title>Qadi Mohammad | Portfolio</title>  
  <link rel="stylesheet" href="style.css" />  
</head>  
<body>  
  
  <header>  
    <nav class="navbar">  
      <h2 class="logo">Qadi Mohammad</h2>  
      <ul class="nav-links">  
        <li><a href="#about">About</a></li>  
        <li><a href="#skills">Skills</a></li>  
        <li><a href="#projects">Projects</a></li>  
        <li><a href="#contact">Contact</a></li>  
      </ul>  
      <button id="themeBtn">Toggle Theme</button>  
    </nav>  
  </header>  
  
  <section class="hero">  
    <h1>Hello, I'm Qadi Mohammad</h1>  
    <p>Aspiring Frontend Developer | Junior Software Engineer</p>  
    <button onclick="scrollToSection('projects')">View Projects</button>  
  </section>  
  
  <section id="about" class="section">  
    <h2>About Me</h2>  
    <p>  
      I am a final-year Computer Science (AI & ML) student passionate about  
      web development and software engineering. I enjoy building responsive,  
      user-friendly websites using HTML, CSS, and JavaScript.  
    </p>  
  </section>  
  
  <section id="skills" class="section">  
    <h2>Skills</h2>  
    <div class="skills-container">  
      <span>HTML5</span>  
      <span>CSS3</span>  
      <span>JavaScript</span>  
      <span>React.js</span>  
      <span>Python</span>  
      <span>Git/GitHub</span>  
    </div>  
  </section>  
  
  <section id="projects" class="section">  
    <h2>Projects</h2>  
    <div class="project-card">  
      <h3>Portfolio Website</h3>  
      <p>A responsive personal portfolio website built using HTML, CSS, and JavaScript.</p>  
    </div>  
    <div class="project-card">  
      <h3>Call Center Simulation</h3>  
      <p>Python-based simulation project to optimize call center operations.</p>  
    </div>  
  </section>  
  
  <section id="contact" class="section">  
    <h2>Contact Me</h2>  
    <p>Email: qadi.mohammad04@gmail.com</p>  
    <p>Phone: +91 8240256121</p>  
    <button onclick="showMessage()">Say Hello</button>  
    <p id="message"></p>  
  </section>  
  
  <footer>  
    <p>© 2026 Qadi Mohammad. All rights reserved.</p>  
  </footer>  
  
  <script src="script.js"></script>  
</body>  
</html>  
