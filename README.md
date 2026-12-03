# Dribble
Case Study: Dribble Clone
Date:
AIM:
To create a simplified clone of Dribbble (https://dribbble.com/) landing page.

DESIGN STEPS:
Start the program.



Create a new HTML file named index.html.



Set the document structure using HTML5.



Include the Bootstrap CSS CDN link in the head section.



Create a responsive navigation bar using Bootstrap Navbar.



Add the Dribbble logo and navigation menu items.



Create a hero section with a heading, description, and search button.



Add a content section to display different design categories.



Use Bootstrap cards to display design images and descriptions.



Arrange the cards using Bootstrap Grid System.



Add a footer section containing useful links and social media information.



Apply custom CSS to improve the appearance of the webpage.



Use Bootstrap responsive classes to make the webpage mobile-friendly.



Save the HTML file and open it in a web browser.



Verify the output and stop the program.

PROGRAM :

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport"
          content="width=device-width, initial-scale=1.0">

    <title>Dribbble Landing Page</title>

    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css"
          rel="stylesheet">

    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f8f8f8;
        }

        .navbar {
            background-color: white;
        }

        .logo {
            color: #ea4c89;
            font-size: 28px;
            font-weight: bold;
        }

        .hero {
            text-align: center;
            padding: 80px 20px;
            background-color: #fce8ef;
        }

        .hero h1 {
            font-size: 45px;
            font-weight: bold;
        }

        .hero p {
            font-size: 18px;
            margin-top: 15px;
        }

        .btn-pink {
            background-color: #ea4c89;
            color: white;
            border-radius: 25px;
            padding: 10px 25px;
        }

        .btn-pink:hover {
            background-color: #d63375;
            color: white;
        }

        .design-card {
            border: none;
            border-radius: 15px;
            overflow: hidden;
            transition: 0.3s;
        }

        .design-card:hover {
            transform: translateY(-5px);
        }

        .design-card img {
            height: 220px;
            object-fit: cover;
        }

        footer {
            background-color: #222;
            color: white;
            padding: 35px;
            text-align: center;
        }
    </style>
</head>

<body>

<!-- Navigation Bar -->
<nav class="navbar navbar-expand-lg navbar-light shadow-sm">
    <div class="container">

        <a class="navbar-brand logo" href="#">
            dribbble
        </a>

        <button class="navbar-toggler" type="button"
                data-bs-toggle="collapse"
                data-bs-target="#menu">
            <span class="navbar-toggler-icon"></span>
        </button>

        <div class="collapse navbar-collapse" id="menu">

            <ul class="navbar-nav ms-auto">
                <li class="nav-item">
                    <a class="nav-link" href="#explore">Explore</a>
                </li>

                <li class="nav-item">
                    <a class="nav-link" href="#designs">Designs</a>
                </li>

                <li class="nav-item">
                    <a class="nav-link" href="#about">About</a>
                </li>
            </ul>

            <a href="#designs"
               class="btn btn-pink ms-lg-3 mt-2 mt-lg-0">
                Get Started
            </a>

        </div>
    </div>
</nav>

<!-- Hero Section -->
<section class="hero" id="explore">

    <div class="container">

        <h1>Discover the World's<br>
            Top Creative Designs</h1>

        <p>
            Explore inspiring designs from creative
            professionals around the world.
        </p>

        <a href="#designs" class="btn btn-pink mt-3">
            Explore Designs
        </a>

    </div>
</section>

<!-- Design Categories -->
<section class="container my-5" id="designs">

    <h2 class="text-center fw-bold mb-4">
        Explore Creative Designs
    </h2>

    <div class="row g-4">

        <!-- Card 1 -->
        <div class="col-md-4 col-sm-6">

            <div class="card design-card shadow-sm">

                <img src="https://images.unsplash.com/photo-1558655146-d09347e92766?w=600"
                     class="card-img-top"
                     alt="Graphic design">

                <div class="card-body">
                    <h5 class="card-title">Graphic Design</h5>
                    <p class="card-text">
                        Explore creative graphic design ideas.
                    </p>
                    <a href="#" class="btn btn-pink">
                        View Design
                    </a>
                </div>

            </div>
        </div>

        <!-- Card 2 -->
        <div class="col-md-4 col-sm-6">

            <div class="card design-card shadow-sm">

                <img src="https://images.unsplash.com/photo-1460925895917-afdab827c52f?w=600"
                     class="card-img-top"
                     alt="Web design">

                <div class="card-body">
                    <h5 class="card-title">Web Design</h5>
                    <p class="card-text">
                        Discover modern website designs.
                    </p>
                    <a href="#" class="btn btn-pink">
                        View Design
                    </a>
                </div>

            </div>
        </div>

        <!-- Card 3 -->
        <div class="col-md-4 col-sm-6">

            <div class="card design-card shadow-sm">

                <img src="https://images.unsplash.com/photo-1559028012-481c04fa702d?w=600"
                     class="card-img-top"
                     alt="UI UX design">

                <div class="card-body">
                    <h5 class="card-title">UI/UX Design</h5>
                    <p class="card-text">
                        Find beautiful user interface designs.
                    </p>
                    <a href="#" class="btn btn-pink">
                        View Design
                    </a>
                </div>

            </div>
        </div>

    </div>
</section>

<!-- About Section -->
<section class="container text-center my-5" id="about">

    <h2 class="fw-bold">About Our Platform</h2>

    <p class="mt-3">
        Our platform helps designers discover inspiration,
        explore creative ideas and showcase their work.
        Join our creative community and get inspired.
    </p>

    <a href="#explore" class="btn btn-pink">
        Learn More
    </a>

</section>

<!-- Footer -->
<footer>

    <h3>dribbble</h3>

    <p>
        Discover creativity. Share inspiration.
        Connect with designers.
    </p>

    <p>
        Home | Explore | Designs | About
    </p>

    <p>
        &copy; 2026 Creative Designs.
        All Rights Reserved.
    </p>

</footer>

<!-- Bootstrap JavaScript -->
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js">
</script>

</body>
</html>

OUTPUT:

<img width="1536" height="1024" alt="Creative Designs Pink Portfolio Landing Page" src="https://github.com/user-attachments/assets/c0a748dd-e303-4789-bec9-fb1a10c6ce5d" />

RESULT:
The project for responsive web design in creating a clone of dribble.com is completed successfully.
