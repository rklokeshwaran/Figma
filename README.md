# Ex08 Event Registration Web Application
## Date:

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
'''
event.html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Saveetha Engineering College - Event Registration</title>
    <link rel="stylesheet" href="style.css">

    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700;800&display=swap" rel="stylesheet">
</head>
<body>


    <header class="navbar">
        <img src="logo.png" alt="Saveetha Logo" class="nav-logo">
        <h1>Saveetha college of Engineering</h1>
    </header>

    <!-- Main Container with Faded Building Background -->
    <main class="main-section">
        
        <!-- Left Side Info & Logo -->
        <div class="left-content">
            <div class="logo-card">
                <img src="logo.png" alt="Saveetha Engineering College Logo">
            </div>

            <h2 class="college-title">SAVEETHA ENGINEERING COLLEGE</h2>

            <p class="description">
                We’re proudly here to present the all India<br>
                Direction fest. Then why are you waiting.
            </p>

            <div class="tagline">
                <p>REGISTER AND GO AHEAD</p>
                <p>LIGHT, CAMERA AND ACTION</p>
            </div>
        </div>

        <div class="right-content">
            <div class="form-card">
                <h2 class="form-title">EVENT REGISTRATION</h2>

                <form action="#" method="POST">
                    <div class="input-group">
                        <label for="name">NAME:</label>
                        <input type="text" id="name" name="name" required>
                    </div>

                    <div class="input-group">
                        <label for="email">E mail Address:</label>
                        <input type="email" id="email" name="email" required>
                    </div>

                    <div class="input-group">
                        <label for="event1">Event-1</label>
                        <input type="text" id="event1" name="event1" class="short-input">
                    </div>

                    <div class="input-group">
                        <label for="event2">Event-2</label>
                        <input type="text" id="event2" name="event2" class="short-input">
                    </div>

                    <div class="input-group">
                        <label for="event3">Event-3</label>
                        <input type="text" id="event3" name="event3" class="short-input">
                    </div>

                    <button type="submit" class="register-btn">REGISTER</button>
                </form>

                <a href="#events" class="events-link">Kindly check our events list</a>
            </div>
        </div>

    </main>

</body>
</html>
style.css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Poppins', sans-serif;
}

body {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
}

.navbar {
    background-color: #ffffff;
    padding: 10px 30px;
    display: flex;
    align-items: center;
    gap: 15px;
    box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
    z-index: 10;
}

.nav-logo {
    width: 45px;
    height: 45px;
    object-fit: contain;
}

.navbar h1 {
    font-size: 1.5rem;
    font-weight: 700;
    color: #000000;
}

.main-section {
    flex: 1;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 40px 6%;
    position: relative;
    /* Replace 'campus-bg.jpg' with your college building image */
    background: linear-gradient(rgba(195, 210, 225, 0.78), rgba(195, 210, 225, 0.78)), 
                url('campus-bg.jpg') no-repeat center center/cover;
}

/* Left Side Styling */
.left-content {
    flex: 1;
    display: flex;
    flex-direction: column;
    align-items: center;
    text-align: center;
    padding-right: 30px;
}

.logo-card {
    background-color: #ffffff;
    padding: 15px;
    border-radius: 4px;
    box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
    margin-bottom: 25px;
}

.logo-card img {
    width: 190px;
    height: auto;
    display: block;
}

.college-title {
    color: #ffffff;
    font-size: 1.65rem;
    font-weight: 700;
    letter-spacing: 0.5px;
    text-shadow: 1px 2px 4px rgba(0, 0, 0, 0.35);
    margin-bottom: 25px;
}

.description {
    color: #ffffff;
    font-size: 1.05rem;
    font-weight: 600;
    line-height: 1.6;
    text-shadow: 1px 1px 3px rgba(0, 0, 0, 0.35);
    margin-bottom: 30px;
}

.tagline p {
    color: #ffffff;
    font-size: 1.15rem;
    font-weight: 700;
    line-height: 1.6;
    text-shadow: 1px 2px 4px rgba(0, 0, 0, 0.35);
}

/* Right Side Registration Card */
.right-content {
    flex: 1;
    display: flex;
    justify-content: center;
}

.form-card {
    background-color: #ffffff;
    width: 100%;
    max-width: 480px;
    padding: 40px 35px;
    border-radius: 45px;
    box-shadow: 0 10px 25px rgba(0, 0, 0, 0.1);
    text-align: center;
}

.form-title {
    color: #0000d6;
    font-size: 1.5rem;
    font-weight: 800;
    margin-bottom: 35px;
    letter-spacing: 0.5px;
}

.input-group {
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin-bottom: 20px;
    text-align: left;
}

.input-group label {
    font-size: 0.9rem;
    font-weight: 700;
    color: #222222;
    width: 32%;
}

.input-group input {
    width: 68%;
    padding: 8px 15px;
    border: 1.5px solid #555555;
    border-radius: 25px;
    outline: none;
    font-size: 0.95rem;
    transition: border-color 0.3s;
}

.input-group input.short-input {
    width: 60%;
    margin-right: auto;
    margin-left: 10px;
}

.input-group input:focus {
    border-color: #0000d6;
}

.register-btn {
    width: 85%;
    padding: 14px;
    margin-top: 25px;
    margin-bottom: 18px;
    background-color: #9b6bcc;
    color: #ffffff;
    font-size: 1.25rem;
    font-weight: 700;
    border: none;
    border-radius: 35px;
    cursor: pointer;
    letter-spacing: 1px;
    transition: background-color 0.3s ease;
}

.register-btn:hover {
    background-color: #8452b8;
}

.events-link {
    display: block;
    color: #0000d6;
    font-size: 0.85rem;
    font-weight: 700;
    text-decoration: none;
}

.events-link:hover {
    text-decoration: underline;
}

/* Responsive Design for Mobile */
@media (max-width: 850px) {
    .main-section {
        flex-direction: column;
        padding: 30px 20px;
        gap: 40px;
    }

    .left-content {
        padding-right: 0;
    }

    .input-group {
        flex-direction: column;
        align-items: flex-start;
        gap: 6px;
    }

    .input-group label,
    .input-group input,
    .input-group input.short-input {
        width: 100%;
        margin-left: 0;
    }
}
'''

## OUTPUT:
![alt text](image.png)

## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
