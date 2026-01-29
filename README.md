<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="keywords" content="html, css, javascript, software">
    <link rel="stylesheet" href="style.css">
    <title>portfolio</title>
    <!-- <script src="java.js"></script> -->
     <script src="style.js">defer</script>
</head>
<body> 
    <header>
        <h1>Heema</h1>
        <p>Web Developer and Designer</p>
    </header>
    <nav>
        <input type="checkbox" id="menu-toggle" class="menu-toggle">
        <label for="menu-toggle" class="menu-icon">
            <span class="icon"></span>
        </label>
        <ul class="nav-list">
            <li><a href="#home">Home</a></li>
            <li><a href="#projects">projects</a></li>
            <li><a href="#form contact">form contact</a></li>
            <li><a>
                <form action="/search" method="get">
                    <input type="text" placeholder="search">
                    <button>send</button>
                </form>
            </a></li>
            
            
        </ul>
    </nav>
    <main>
        <section id="home" class="my-profile slide-right " >  
        <div class="media"></div> 
            <h2>About me</h2>
            <p>
                I am Heema aimimg to become a software developer wth skills and knowledge of html,scc,javascript
                <br>Interested in working and learning wth serious and dedicated individuals who has the same
                <br>or similar goals as mine
                <br>hoping to meet great people in my field too. </p>
            <h2>A short video of myself</h2>
            <video controls width="150">
                <source src="videos/WhatsApp Video 2025-08-13 at 22.27.40_2d4a7eec.mp4"type="video/mp4">
            </video><br>

            <h2>A short message to upcoming developers</h2>
            <audio>
                <source src="" type="">
                This audio format is not supported by your browser
            </audio>
            
            
        </section>
        <hr>
        <section id="projects" class="slide-left">
            <table border="1">
                <thead>
                    <tr>
                        <th>project number</th>
                        <th>project name</th>
                        <th>Description</th>
                        
                    </tr>
                </thead>
                <tbody>
                    <tr>  
                        <td>1</td>
                        <td>Student Attendance system</td>
                        <td>A web system for taking student attendance</td>
                    
                    </tr>
                </tbody>
                    <tr>
                        <td>2</td>
                        <td>portfolio Website</td>
                        <td>The website uses html, css and javascript</td>
                        
                    </tr>
                </tbody>
                   <tr>
                     <td>3</td>
                     <td>Travel and Tour</td>
                     <td>where true life starts</td>

                   </tr>
                   <tr>
                    <td>4</td>
                    <td>savings and loans</td>
                    <td>invest in your life</td>
                   </tr>
            </table>
        
        </section><br>
        
        <section id="form contact" class="slide-right">
            <form action="/submit" method="post">
                <label for="f_name">First Name</label>
                <input name="f_name" id="f_name" type="text" placeholder="Enter your first name" required><br>
                <label for="l_name">Last Name</label>
                <input name="l_name" id="l_name" type="text" placeholder="Enter your last name" required><br>
                <label for="contact">Contact</label>
                <input name="contact" id="contact" type="tel" placeholder="Enter your contact" required><br>
                <label for="DOB">Date of Birth</label>
                <input name="DOB" id="DOB" type="date" placeholder="Enter your date of birth" required><br>
                <label>country</label>
                <select id="country" name="country">
                    <option>--select your country--</option>
                    <option>Ghana</option>
                    <option>Nigeria</option>
                    <option>togo</option>
                </select><br>
                <label for="Email">Email</label>
                <input name="Email" id="Email" type="email" placeholder="Enter your Email" required><br>
                <label for="pas">password</label>
                <input name="pas" id="pas" type="password" placeholder="Enter your password" required><br><br>
                <button type="submit">submit</button>

            </form>

        </section>
    </main>
    <footer>
        <p>&copy; 2025 Rahima Abdul Rahman @rahimaabdulrahman155.gmail.com portfolio&reg; +233262054751 by GSA</p>
    </footer>
    <br>
    <br>
    <br>
    <br>
    <script src="style.js"></script>
</body>
</html>

