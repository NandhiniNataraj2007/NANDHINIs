
<html lang="en">

<head>

<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>AI Resume Analyzer</title>

<style>

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}

body {
    background: #f3f4ff;
    color: #222;
}

header {
    background: linear-gradient(120deg,#251b67,#6955e8);
    color: white;
    padding: 25px 8%;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo {
    font-size: 25px;
    font-weight: bold;
}

nav a {
    color: white;
    text-decoration: none;
    margin-left: 25px;
}

.hero {
    text-align: center;
    padding: 75px 20px 40px;
}

.hero h1 {
    font-size: 42px;
    color: #302078;
    margin-bottom: 15px;
}

.hero h1 span {
    color: #8064ed;
}

.hero p {
    color: #666;
    font-size: 17px;
    line-height: 1.6;
}

.container {
    max-width: 850px;
    margin: 30px auto;
    padding: 35px;
    background: white;
    border-radius: 20px;
    box-shadow: 0 8px 30px rgba(0,0,0,0.08);
}

.upload-box {
    border: 2px dashed #8064ed;
    background: #f8f7ff;
    padding: 45px 20px;
    text-align: center;
    border-radius: 15px;
}

.upload-box h2 {
    color: #302078;
    margin-bottom: 15px;
}

.upload-box p {
    color: #777;
    margin-bottom: 20px;
}

input[type="file"] {
    margin: 15px;
    max-width: 100%;
}

button {
    background: linear-gradient(120deg,#5140bd,#9575ff);
    border: none;
    padding: 14px 35px;
    color: white;
    font-size: 16px;
    border-radius: 30px;
    cursor: pointer;
    margin-top: 15px;
}

button:hover {
    transform: scale(1.04);
    background: #39258e;
}

.results {
    margin-top: 35px;
    padding: 25px;
    background: #f8f7ff;
    border-radius: 15px;
}

.results h2 {
    color: #39258e;
    margin-bottom: 20px;
}

.score {
    font-size: 45px;
    font-weight: bold;
    color: #6547d5;
    text-align: center;
    padding: 20px;
}

h3 {
    margin: 20px 0 12px;
    color: #39258e;
}

.skill {
    display: inline-block;
    background: #e0dcff;
    color: #39258e;
    padding: 9px 15px;
    border-radius: 20px;
    margin: 5px;
}

.missing {
    background: #ffe3e3;
    color: #b52c2c;
}

ul {
    padding-left: 25px;
    line-height: 2;
}

footer {
    text-align: center;
    background: #251b67;
    color: white;
    padding: 25px;
    margin-top: 60px;
}

@media(max-width:600px) {

    header {
        flex-direction: column;
        gap: 15px;
    }

    .hero h1 {
        font-size: 30px;
    }

    .container {
        margin: 20px;
        padding: 20px;
    }

}

</style>

</head>

<body>

<header>

    <div class="logo">AI Resume Analyzer</div>

    <nav>
        <a href="/">Home</a>
        <a href="#analyzer">Analyzer</a>
        <a href="#about">About</a>
    </nav>

</header>


<section class="hero">

    <h1>
        Smart <span>AI Resume</span> Analyzer
    </h1>

    <p>
        Analyze your resume, identify your skills and
        improve your career opportunities.
        <br>
        Upload your resume and get instant analysis!
    </p>

</section>


<section class="container" id="analyzer">

    <form action="/analyze"
          method="POST"
          enctype="multipart/form-data">

        <div class="upload-box">

            <h2>Upload Your Resume</h2>

            <p>
                Select your resume in PDF, DOCX or TXT format.
            </p>

            <input
                type="file"
                name="resume"
                accept=".pdf,.docx,.txt"
                required
            >

            <br>

            <button type="submit">
                Analyze Resume
            </button>

        </div>

    </form>


    {% if analyzed %}

    <div class="results">

        <h2>Resume Analysis Results</h2>

        <div class="score">
            {{ score }}%
            <p style="font-size:16px;color:#555;">
                Resume Keyword Match Score
            </p>
        </div>


        <h3>Detected Skills</h3>

        {% if skills %}

            {% for skill in skills %}
                <span class="skill">{{ skill }}</span>
            {% endfor %}

        {% else %}

            <p>No matching skills detected.</p>

        {% endif %}


        <h3>Skills to Consider Adding</h3>

        {% for skill in missing %}

            <span class="skill missing">
                {{ skill }}
            </span>

        {% endfor %}


        <h3>Improvement Suggestions</h3>

        <ul>

        {% if suggestions %}

            {% for suggestion in suggestions %}

                <li>{{ suggestion }}</li>

            {% endfor %}

        {% else %}

            <li>
                Your resume contains the checked sections.
            </li>

        {% endif %}

        </ul>

    </div>

    {% endif %}

</section>


<section class="hero" id="about">

    <h1>About Our Project</h1>

    <p>
        AI Resume Analyzer helps students and job seekers
        evaluate their resumes using automated
        keyword matching technology.
    </p>

</section>


<footer>

    <p>© 2026 AI Resume Analyzer | All Rights Reserved</p>

    <p>Developed using Python, Flask, HTML and CSS</p>

</footer>

</body>

</html>
