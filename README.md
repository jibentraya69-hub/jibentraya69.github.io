# jibentraya69.github.io
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Jiben M. Traya | My Portfolio</title>

<style>
:root {
    --main-bg: #081522;
    --secondary-bg: #102338;
    --card-bg: #172b40;
    --main-color: #55b9ff;
    --text-color: #f7fbff;
    --muted: #c0cfdd;
    --border: rgba(85,185,255,.3);
}

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    scroll-behavior: smooth;
}

body {
    font-family: Arial, sans-serif;
    background: var(--main-bg);
    color: var(--text-color);
    line-height: 1.6;
}

/* HEADER */
header {
    background: var(--secondary-bg);
    padding: 18px 8%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    position: sticky;
    top: 0;
    z-index: 100;
    border-bottom: 1px solid var(--border);
}

.logo {
    color: var(--main-color);
    font-size: 22px;
    font-weight: bold;
}

nav a {
    color: var(--text-color);
    text-decoration: none;
    margin-left: 20px;
    font-size: 14px;
}

nav a:hover {
    color: var(--main-color);
}

/* GENERAL SECTION */
section {
    padding: 85px 8%;
    scroll-margin-top: 70px;
}

.section-title {
    text-align: center;
    color: var(--main-color);
    font-size: 32px;
    margin-bottom: 35px;
}

/* HOME */
.hero {
    min-height: 90vh;
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 40px;
}

.hero-text {
    max-width: 600px;
}

.hero h1 {
    font-size: clamp(35px, 6vw, 58px);
    margin-bottom: 15px;
}

.hero h1 span {
    color: var(--main-color);
}

.hero p {
    color: var(--muted);
    margin-bottom: 25px;
}

.profile {
    width: 280px;
    height: 280px;
    border-radius: 50%;
    border: 5px solid var(--main-color);
    object-fit: cover;
    box-shadow: 0 0 30px rgba(85,185,255,.25);
}

/* BUTTON */
.btn {
    display: inline-block;
    background: var(--main-color);
    color: #081522;
    padding: 12px 25px;
    border-radius: 25px;
    text-decoration: none;
    font-weight: bold;
}

.btn:hover {
    opacity: .85;
}

/* ABOUT */
.about-content {
    max-width: 850px;
    margin: auto;
    text-align: center;
    color: var(--muted);
}

/* CARDS */
.cards {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 22px;
}

.card {
    background: var(--card-bg);
    padding: 25px;
    border-radius: 15px;
    border: 1px solid var(--border);
    transition: .3s;
}

.card:hover {
    transform: translateY(-7px);
    border-color: var(--main-color);
}

.card h3 {
    color: var(--main-color);
    margin-bottom: 10px;
}

.card p {
    color: var(--muted);
}

.project-link {
    display: inline-block;
    margin-top: 15px;
    color: var(--main-color);
    text-decoration: none;
    font-weight: bold;
}

.project-link:hover {
    text-decoration: underline;
}

/* CONTACT */
.contact {
    text-align: center;
}

.contact p {
    color: var(--muted);
    margin-bottom: 20px;
}

/* FOOTER */
footer {
    background: var(--secondary-bg);
    text-align: center;
    padding: 20px;
    color: var(--muted);
}

/* RESPONSIVE DESIGN */
@media(max-width: 850px) {
    .cards {
        grid-template-columns: repeat(2, minmax(0, 1fr));
    }
}

@media(max-width: 700px) {
    header {
        flex-direction: column;
        gap: 12px;
    }

    nav {
        display: flex;
        flex-wrap: wrap;
        justify-content: center;
        gap: 12px;
    }

    nav a {
        margin: 0;
    }

    .hero {
        flex-direction: column-reverse;
        text-align: center;
        justify-content: center;
    }

    .profile {
        width: 210px;
        height: 210px;
    }

    section {
        padding: 65px 6%;
    }

    .cards {
        grid-template-columns: 1fr;
    }
}
</style>
</head>

<body>

<!-- HEADER -->
<header>
    <div class="logo">JIBEN.</div>

    <nav>
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#hobbies">Hobbies</a>
        <a href="#projects">Projects</a>
        <a href="#contact">Contact</a>
    </nav>
</header>

<!-- HOME -->
<section class="hero" id="home">

    <div class="hero-text">
        <p>Hello! Welcome to my portfolio.</p>

        <h1>I'm <span>Jiben M. Traya</span></h1>

        <p>
            A hardworking student who is interested in coding,
            technology, and running. I enjoy learning new things
            and improving my skills every day.
        </p>

        <a href="#about" class="btn">Explore My Portfolio</a>
    </div>

    <img
        class="profile"
        src="https://drive.google.com/thumbnail?id=1vVwtYNG1ElDTL0FZXUz52qZsrztP0NHk&sz=w1000"
        alt="Jiben's Profile Picture"
        onerror="this.onerror=null;this.src='https://placehold.co/300x300/102338/55b9ff?text=My+Photo';"
    >

</section>

<!-- ABOUT -->
<section id="about">

    <h2 class="section-title">About Me</h2>

    <div class="about-content">
        <p>
            Hi! I am Jiben M. Traya. I am a hardworking and
            determined student who enjoys learning about technology
            and computer programming. I am interested in coding
            because I want to understand how websites and applications
            are created. I also love running because it helps me
            stay active and focused. My goal is to continue learning,
            improve my skills, and become better at what I do.
        </p>
    </div>

</section>

<!-- HOBBIES -->
<section id="hobbies">

    <h2 class="section-title">My Hobbies</h2>

    <div class="cards">

        <div class="card">
            <h3>💻 Coding</h3>
            <p>
                I enjoy creating websites and learning
                different programming languages.
            </p>
        </div>

        <div class="card">
            <h3>🏃 Running</h3>
            <p>
                Running is one of my favorite activities.
                It helps me stay active and disciplined.
            </p>
        </div>

        <div class="card">
            <h3>🎧 Music</h3>
            <p>
                I enjoy listening to music during my
                free time.
            </p>
        </div>

        <div class="card">
            <h3>📚 Learning</h3>
            <p>
                I like learning new skills and discovering
                new things about technology.
            </p>
        </div>

    </div>

</section>

<!-- PROJECTS: 7 WORKING LINKS -->
<section id="projects">

    <h2 class="section-title">My Projects</h2>

    <div class="cards" id="projectContainer">

        <!-- PROJECT 1 -->
        <div class="card">
            <h3>Project 1</h3>
            <p>TWO TYPE OF COMPUTER.</p>

            <a
                href="https://drive.google.com/file/d/105qqgO0qz4ygAO0rBa-WACWU3kwHHLtk/view?usp=drivesdk"
                class="project-link"
                target="_blank"
                rel="noopener noreferrer">
                View Project →
            </a>
        </div>

        <!-- PROJECT 2 -->
        <div class="card">
            <h3>Project 2</h3>
            <p>Introduction to Computing.</p>

            <a
                href="https://drive.google.com/file/d/1a1OEdU6vZy72DAC6NKN83hdcuagzLNYm/view?usp=drivesdk"
                class="project-link"
                target="_blank"
                rel="noopener noreferrer">
                View Project →
            </a>
        </div>

        <!-- PROJECT 3 -->
        <div class="card">
            <h3>Project 3</h3>
            <p>Computer Networks.</p>

            <a
                href="https://drive.google.com/file/d/1cJgwL3NiRcwFTAt1YkNjfTsKup_5Bw7F/view?usp=drivesdk"
                class="project-link"
                target="_blank"
                rel="noopener noreferrer">
                View Project →
            </a>
        </div>

        <!-- PROJECT 4 -->
        <div class="card">
            <h3>Project 4</h3>
            <p>Data and Information.</p>

            <a
                href="https://drive.google.com/file/d/10ltWYhxW-csYhT-_Z-7IcoycsVX9Ydd7/view?usp=drivesdk"
                class="project-link"
                target="_blank"
                rel="noopener noreferrer">
                View Project →
            </a>
        </div>

        <!-- PROJECT 5 -->
        <div class="card">
            <h3>Project 5</h3>
            <p>Web Development.</p>

            <a
                href="https://drive.google.com/file/d/1T6aAVQ3wX7QYTN8YkLiEhx6RqtA-grnV/view?usp=drivesdk"
                class="project-link"
                target="_blank"
                rel="noopener noreferrer">
                View Project →
            </a>
        </div>

        <!-- PROJECT 6 -->
        <div class="card">
            <h3>Project 6</h3>
            <p>Cyber Security.</p>

            <a
                href="https://drive.google.com/file/d/1QiYCwVE1NZNpQ3RnG4Roee3MIOwdcLSb/view?usp=drivesdk"
                class="project-link"
                target="_blank"
                rel="noopener noreferrer">
                View Project →
            </a>
        </div>

        <!-- PROJECT 7 -->
        <div class="card">
            <h3>Project 7</h3>
            <p>JavaScript.</p>

            <a
                href="https://drive.google.com/drive/folders/1j2cfnhddO1-tmMpTztZlCuAYTUTUiPrt"
                class="project-link"
                target="_blank"
                rel="noopener noreferrer">
                View Project →
            </a>
        </div>

    </div>

</section>

<!-- CONTACT -->
<section id="contact" class="contact">

    <h2 class="section-title">Contact Me</h2>

    <p>
        Thank you for visiting my portfolio!
        You can contact me through my email.
    </p>

    <a href="mailto:jiben.traya@csucc.edu.ph" class="btn">
        Send Me an Email
    </a>

</section>

<!-- FOOTER -->
<footer>
    <p>© 2026 Jiben M. Traya | My Personal Portfolio</p>
    <p>Designed with HTML, CSS, and JavaScript</p>
</footer>

<script>
console.log("Welcome to Jiben's Portfolio!");
</script>

</body>
</html>
