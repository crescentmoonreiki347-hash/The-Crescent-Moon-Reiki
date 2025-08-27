<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Crescent Moon Reiki</title>
    <!-- Use the Inter font from Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;700&display=swap" rel="stylesheet">
    <!-- Load Tailwind CSS from CDN for easy styling -->
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #F7FAFC; /* Softer background color */
        }
        /* Smooth scrolling for anchor links */
        html {
            scroll-behavior: smooth;
        }
    </style>
</head>
<body class="text-gray-800">

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-50 bg-white shadow-md">
        <nav class="container mx-auto px-6 py-4 flex justify-between items-center">
            <a href="#" class="text-2xl font-bold text-gray-900">Crescent Moon Reiki</a>
            <div class="space-x-8 hidden md:block">
                <a href="#what-is-reiki" class="text-lg font-medium hover:text-purple-600 transition-colors duration-300">What is Reiki?</a>
                <a href="#services" class="text-lg font-medium hover:text-purple-600 transition-colors duration-300">Services</a>
                <a href="#contact" class="text-lg font-medium hover:text-purple-600 transition-colors duration-300">Contact</a>
            </div>
            <!-- Mobile Menu Button - hidden on desktop -->
            <button id="mobile-menu-button" class="md:hidden p-2 rounded-md focus:outline-none focus:ring-2 focus:ring-purple-500">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16m-7 6h7"></path>
                </svg>
            </button>
        </nav>
        <!-- Mobile Menu - hidden by default, toggled with JS -->
        <div id="mobile-menu" class="hidden md:hidden bg-white px-6 py-2 pb-4">
            <a href="#what-is-reiki" class="block py-2 text-lg font-medium hover:text-purple-600 transition-colors duration-300">What is Reiki?</a>
            <a href="#services" class="block py-2 text-lg font-medium hover:text-purple-600 transition-colors duration-300">Services</a>
            <a href="#contact" class="block py-2 text-lg font-medium hover:text-purple-600 transition-colors duration-300">Contact</a>
        </div>
    </header>

    <!-- Main Content Sections -->
    <main>
        <!-- Hero Section -->
        <section id="hero" class="container mx-auto py-20 px-6 text-center">
            <div class="flex flex-col items-center">
                <img src="https://placehold.co/400x250/E5E7EB/6B7280?text=Crescent+Moon+Image" alt="Image of a crescent moon and calming elements" class="rounded-xl shadow-lg mb-8 w-full max-w-xl">
                <h1 class="text-5xl font-extrabold text-gray-900 mb-4 leading-tight">Harmonize Your Mind, Body, and Spirit</h1>
                <p class="text-xl text-gray-600 max-w-2xl mx-auto mb-8">
                    Discover the restorative power of Reiki with Crescent Moon Reiki, your guide to balance,
                    healing, and inner peace.
                </p>
                <a href="#contact" class="bg-purple-600 text-white font-bold py-3 px-8 rounded-full shadow-lg hover:bg-purple-700 transition-colors duration-300">
                    Book a Session
                </a>
            </div>
        </section>

        <!-- What is Reiki Section -->
        <section id="what-is-reiki" class="container mx-auto py-20 px-6">
            <h2 class="text-4xl font-bold text-center text-gray-900 mb-12">What is Reiki?</h2>
            <div class="bg-white rounded-xl shadow-lg p-8 md:p-12">
                <p class="text-lg text-gray-600 leading-relaxed mb-6">
                    Reiki (pronounced "ray-key") is a Japanese technique for stress reduction and relaxation that also promotes healing. It is administered by "laying on hands" and is based on the idea that an unseen "life force energy" flows through us and is what causes us to be alive. If one's "life force energy" is low, then we are more likely to get sick or feel stress, and if it is high, we are more capable of being happy and healthy.
                </p>
                <p class="text-lg text-gray-600 leading-relaxed">
                    A treatment feels like a wonderful glowing radiance that flows through and around you. Reiki treats the whole person including body, emotions, mind, and spirit creating many beneficial effects that include relaxation and feelings of peace, security, and wellbeing.
                </p>
            </div>
        </section>

        <!-- Services Section -->
        <section id="services" class="container mx-auto py-20 px-6">
            <h2 class="text-4xl font-bold text-center text-gray-900 mb-12">Our Services</h2>
            <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-10">
                <!-- Service Card 1 -->
                <div class="bg-white rounded-xl shadow-lg hover:shadow-2xl transition-shadow duration-300 overflow-hidden">
                    <div class="p-6">
                        <h3 class="text-2xl font-semibold text-gray-900 mb-2">Individual Reiki Sessions</h3>
                        <p class="text-gray-600 mb-4">Experience a personalized, one-on-one session to address your specific needs and energy imbalances.</p>
                    </div>
                </div>
                <!-- Service Card 2 -->
                <div class="bg-white rounded-xl shadow-lg hover:shadow-2xl transition-shadow duration-300 overflow-hidden">
                    <div class="p-6">
                        <h3 class="text-2xl font-semibold text-gray-900 mb-2">Distance Healing</h3>
                        <p class="text-gray-600 mb-4">Receive the benefits of Reiki from the comfort of your own home, regardless of your location.</p>
                    </div>
                </div>
                <!-- Service Card 3 -->
                <div class="bg-white rounded-xl shadow-lg hover:shadow-2xl transition-shadow duration-300 overflow-hidden">
                    <div class="p-6">
                        <h3 class="text-2xl font-semibold text-gray-900 mb-2">Group Workshops</h3>
                        <p class="text-gray-600 mb-4">Learn the fundamentals of Reiki and how to use it for self-healing and for others in a supportive group setting.</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- Contact Section -->
        <section id="contact" class="container mx-auto py-20 px-6 text-center">
            <h2 class="text-4xl font-bold text-gray-900 mb-8">Ready to Start Your Journey?</h2>
            <div class="flex flex-col items-center space-y-4">
                <p class="text-xl text-gray-600">Email: <a href="mailto:info@crescentmoonreiki.com" class="text-purple-600 hover:underline">info@crescentmoonreiki.com</a></p>
                <p class="text-xl text-gray-600">Phone: <a href="tel:+15551234567" class="text-purple-600 hover:underline">(555) 123-4567</a></p>
                <a href="#" class="bg-purple-600 text-white font-bold py-3 px-6 rounded-full shadow-lg hover:bg-purple-700 transition-colors duration-300 mt-6">
                    Book a Session Now
                </a>
            </div>
        </section>
    </main>

    <!-- Footer -->
    <footer class="bg-gray-900 text-white py-8 text-center mt-12">
        <div class="container mx-auto px-6">
            <p>© 2025 Crescent Moon Reiki. All rights reserved.</p>
        </div>
    </footer>

    <!-- JavaScript to toggle the mobile menu -->
    <script>
        document.addEventListener('DOMContentLoaded', () => {
            const mobileMenuButton = document.getElementById('mobile-menu-button');
            const mobileMenu = document.getElementById('mobile-menu');

            mobileMenuButton.addEventListener('click', () => {
                mobileMenu.classList.toggle('hidden');
            });
            // Hide menu when a link is clicked
            const navLinks = mobileMenu.querySelectorAll('a');
            navLinks.forEach(link => {
                link.addEventListener('click', () => {
                    mobileMenu.classList.add('hidden');
                });
            });
        });
    </script>

</body>
</html>
