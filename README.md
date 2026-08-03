# Create-a-Personal-Profile-Card

## Create a Personal Profile Card

## Date:

## AIM
To create a personal profile card using HTML and CSS.

## ALGORITHM

### STEP 1
Create an HTML file (index.html)

### STEP 2
Create a CSS file (style.css)

### STEP 3
Add a profile image section.

### STEP 4
Add name and designation.

### STEP 5
Add a short bio/about section.

### STEP 6
Add social media links.

### STEP 7
Define global styles for fonts, colors, and layout.

### STEP 8
Use Flexbox to center the profile card.

### STEP 9
Add hover effects and transitions.

### STEP 10
Make the design responsive.

### STEP 11
Open the HTML file in a browser.

### STEP 12
Check alignment and spacing.

### STEP 13
Fix styling issues if any.

### STEP 14
Save the project.

### STEP 15
Upload the project to GitHub.


# PROGRAM

## index.html

```<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Personal Profile Card</title>

    <!-- Google Font -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600;700&display=swap" rel="stylesheet">

    <!-- CSS -->
    <link rel="stylesheet" href="style.css">
</head>

<body>

    <div class="profile-card">

        <!-- Profile Image -->
        <div class="profile-image">
            <img src="https://i.pravatar.cc/300?img=12" alt="Profile Image">
        </div>

        <!-- Name -->
        <h1>R Naresh kumar</h1>

        <h3>Student | Web Developer</h3>

        <!-- Introduction -->
        <p class="intro">
            Hello! I am a passionate student and aspiring web developer.
            I enjoy learning new technologies and creating beautiful
            and user-friendly websites.
        </p>

        <!-- Hobbies -->
        <h2>My Hobbies</h2>

        <ul class="hobbies">
            <li>📚 Reading</li>
            <li>🎵 Music</li>
            <li>💻 Coding</li>
        </ul>

        <!-- Social Media -->
        <div class="social-links">
            <a href="#" title="Instagram">📷</a>
            <a href="#" title="LinkedIn">💼</a>
            <a href="#" title="GitHub">🐙</a>
        </div>

        <!-- Contact Button -->
        <button class="contact-btn" onclick="contactMe()">
            Contact Me
        </button>

    </div>

    <script>
        function contactMe() {
            alert("Thank you for contacting me!");
        }
    </script>

</body>
</html>
```

## style.css
```
/* Reset */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

/* Body */
body {
    font-family: 'Poppins', sans-serif;
    background: linear-gradient(135deg, #667eea, #764ba2);

    min-height: 100vh;

    display: flex;
    justify-content: center;
    align-items: center;

    padding: 20px;
}

/* Profile Card */
.profile-card {
    width: 360px;

    background-color: white;

    padding: 30px;

    border-radius: 20px;

    text-align: center;

    box-shadow: 0 15px 35px rgba(0, 0, 0, 0.25);

    transition: 0.4s ease;
}

/* Card Hover Animation */
.profile-card:hover {
    transform: translateY(-10px);
    box-shadow: 0 20px 45px rgba(0, 0, 0, 0.3);
}

/* Profile Image */
.profile-image {
    width: 130px;
    height: 130px;

    margin: 0 auto 20px;

    border-radius: 50%;

    padding: 5px;

    background: linear-gradient(135deg, #667eea, #764ba2);
}

.profile-image img {
    width: 100%;
    height: 100%;

    object-fit: cover;

    border-radius: 50%;

    border: 4px solid white;
}

/* Name */
.profile-card h1 {
    color: #222;
    font-size: 28px;
    margin-bottom: 5px;
}

/* Job / Student Title */
.profile-card h3 {
    color: #667eea;
    font-size: 15px;
    font-weight: 500;

    margin-bottom: 18px;
}

/* Introduction */
.intro {
    color: #666;
    font-size: 14px;
    line-height: 1.7;

    margin-bottom: 20px;
}

/* Hobbies Heading */
.profile-card h2 {
    font-size: 20px;
    color: #333;

    margin-bottom: 12px;
}

/* Hobby List */
.hobbies {
    list-style: none;

    display: flex;
    justify-content: center;
    gap: 8px;

    flex-wrap: wrap;

    margin-bottom: 20px;
}

.hobbies li {
    background-color: #f0f2ff;

    color: #555;

    padding: 7px 12px;

    border-radius: 20px;

    font-size: 13px;
}

/* Social Links */
.social-links {
    display: flex;
    justify-content: center;

    gap: 15px;

    margin-bottom: 20px;
}

.social-links a {
    width: 40px;
    height: 40px;

    display: flex;
    align-items: center;
    justify-content: center;

    background-color: #f1f1f1;

    border-radius: 50%;

    text-decoration: none;

    font-size: 18px;

    transition: 0.3s;
}

.social-links a:hover {
    transform: scale(1.15);
    background-color: #667eea;
}

/* Contact Button */
.contact-btn {
    border: none;

    background: linear-gradient(135deg, #667eea, #764ba2);

    color: white;

    padding: 12px 30px;

    border-radius: 25px;

    font-family: 'Poppins', sans-serif;

    font-size: 15px;
    font-weight: 600;

    cursor: pointer;

    transition: 0.3s;
}

/* Button Hover */
.contact-btn:hover {
    transform: scale(1.05);

    box-shadow: 0 8px 20px rgba(102, 126, 234, 0.4);
}

/* Mobile Responsive */
@media (max-width: 480px) {

    body {
        padding: 15px;
    }

    .profile-card {
        width: 100%;
        max-width: 350px;

        padding: 25px 20px;
    }

    .profile-card h1 {
        font-size: 24px;
    }

    .intro {
        font-size: 13px;
    }
}

```
## Output
![alt text](image.png)

## RESULT
The program for creating a personal profile card using HTML and CSS is executed successfully.
