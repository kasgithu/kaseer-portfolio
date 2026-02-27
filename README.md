# kaseer-portfolio
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ibrahim | Frontend • Excel • Design</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap');
        body { font-family: 'Inter', sans-serif; }
        .hero-bg { background-image: linear-gradient(rgba(0,0,0,0.65), rgba(0,0,0,0.75)), url('https://picsum.photos/id/1015/2000/1200'); }
    </style>
</head>
<body class="bg-zinc-950 text-zinc-100">

    <!-- Navbar -->
    <nav class="fixed top-0 w-full bg-zinc-900/90 backdrop-blur-md z-50">
        <div class="max-w-6xl mx-auto px-6 py-5 flex justify-between items-center">
            <div class="text-3xl font-bold tracking-tighter text-emerald-400">IB</div>
            <div class="hidden md:flex gap-10 text-lg">
                <a href="#home" class="hover:text-emerald-400 transition">Home</a>
                <a href="#about" class="hover:text-emerald-400 transition">About</a>
                <a href="#skills" class="hover:text-emerald-400 transition">Skills</a>
                <a href="#projects" class="hover:text-emerald-400 transition">Projects</a>
                <a href="#contact" class="hover:text-emerald-400 transition">Contact</a>
            </div>
            <button onclick="toggleMobileMenu()" class="md:hidden text-3xl">
                <i class="fas fa-bars"></i>
            </button>
        </div>
    </nav>

    <!-- Hero -->
    <section id="home" class="hero-bg min-h-screen flex items-center bg-cover bg-center">
        <div class="max-w-6xl mx-auto px-6 pt-20 grid md:grid-cols-2 gap-12 items-center">
            <div class="space-y-8">
                <h1 class="text-6xl md:text-7xl font-bold leading-tight">
                    Hi, I'm <span class="text-emerald-400">Ibrahim</span>
                </h1>
                <p class="text-4xl text-zinc-300">Frontend Developer • Excel Wizard • Graphic Designer</p>
                <p class="text-xl max-w-lg text-zinc-400">Building pixel-perfect websites, turning data into powerful insights, and creating visuals that tell stories. Proudly based in Lagos, Nigeria.</p>
                
                <div class="flex gap-5">
                    <button onclick="document.getElementById('projects').scrollIntoView({behavior:'smooth'})" 
                            class="bg-emerald-500 hover:bg-emerald-600 px-10 py-5 rounded-2xl text-lg font-semibold transition">
                        See My Work
                    </button>
                    <a href="#" class="border border-zinc-400 hover:border-white px-10 py-5 rounded-2xl text-lg font-semibold transition">
                        Download CV
                    </a>
                </div>
            </div>
            <div class="hidden md:flex justify-end">
                <img src="https://picsum.photos/id/64/550/550" alt="Ibrahim" 
                     class="rounded-3xl shadow-2xl border-4 border-emerald-500/30">
            </div>
        </div>
    </section>

    <!-- About -->
    <section id="about" class="py-24 bg-zinc-900">
        <div class="max-w-6xl mx-auto px-6">
            <h2 class="text-5xl font-bold text-center mb-16">About Me</h2>
            <div class="grid md:grid-cols-2 gap-16 items-center">
                <div>
                    <p class="text-xl leading-relaxed text-zinc-300">
                        I'm a multi-talented creative from Lagos with a passion for clean code, smart data solutions, and beautiful design. 
                        I specialize in turning complex problems into elegant digital experiences — whether it's a responsive website, 
                        an interactive Excel dashboard that saves hours, or eye-catching brand visuals.
                    </p>
                    <p class="mt-8 text-xl leading-relaxed text-zinc-300">
                        Currently open to freelance projects and full-time opportunities in frontend development, data analysis, and design.
                    </p>
                </div>
                <div class="bg-zinc-800 p-8 rounded-3xl">
                    <h3 class="text-emerald-400 text-2xl mb-6">Quick Facts</h3>
                    <ul class="space-y-6 text-lg">
                        <li class="flex gap-4"><span class="text-emerald-400">🌍</span> Based in Lagos, Nigeria</li>
                        <li class="flex gap-4"><span class="text-emerald-400">💻</span> 3+ years building modern web apps</li>
                        <li class="flex gap-4"><span class="text-emerald-400">📊</span> Excel power user &amp; dashboard creator</li>
                        <li class="flex gap-4"><span class="text-emerald-400">🎨</span> Adobe Suite + Figma expert</li>
                    </ul>
                </div>
            </div>
        </div>
    </section>

    <!-- Skills -->
    <section id="skills" class="py-24">
        <div class="max-w-6xl mx-auto px-6">
            <h2 class="text-5xl font-bold text-center mb-16">Skills &amp; Tools</h2>
            <div class="grid md:grid-cols-3 gap-12">
                <!-- Frontend -->
                <div class="bg-zinc-900 p-10 rounded-3xl">
                    <h3 class="text-3xl font-semibold mb-8 flex items-center gap-3"><i class="fa-solid fa-code text-emerald-400"></i> Frontend</h3>
                    <div class="space-y-6 text-lg">
                        <div>HTML5 • CSS3 • Tailwind • JavaScript • React</div>
                        <div>Responsive Design • Framer Motion • Next.js</div>
                        <div>Figma to Code • Performance Optimization</div>
                    </div>
                </div>
                <!-- Excel -->
                <div class="bg-zinc-900 p-10 rounded-3xl">
                    <h3 class="text-3xl font-semibold mb-8 flex items-center gap-3"><i class="fa-solid fa-table text-emerald-400"></i> Excel / Data</h3>
                    <div class="space-y-6 text-lg">
                        <div>Advanced Formulas • Power Query • Pivot Tables</div>
                        <div>Dashboards • VBA Macros • Power BI basics</div>
                        <div>Data Cleaning • Financial Modelling • Automation</div>
                    </div>
                </div>
                <!-- Design -->
                <div class="bg-zinc-900 p-10 rounded-3xl">
                    <h3 class="text-3xl font-semibold mb-8 flex items-center gap-3"><i class="fa-solid fa-palette text-emerald-400"></i> Graphic Design</h3>
                    <div class="space-y-6 text-lg">
                        <div>Photoshop • Illustrator • Figma • Canva</div>
                        <div>Brand Identity • Social Media Graphics</div>
                        <div>UI/UX Design • Print &amp; Digital Assets</div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Projects -->
    <section id="projects" class="py-24 bg-zinc-900">
        <div class="max-w-6xl mx-auto px-6">
            <h2 class="text-5xl font-bold text-center mb-16">Featured Projects</h2>
            
            <!-- Frontend -->
            <div class="mb-20">
                <h3 class="text-3xl font-semibold mb-10 flex items-center gap-3"><i class="fa-solid fa-code"></i> Frontend Development</h3>
                <div class="grid md:grid-cols-3 gap-8">
                    <div class="bg-zinc-800 rounded-3xl overflow-hidden group">
                        <img src="https://picsum.photos/id/201/600/400" class="w-full h-56 object-cover group-hover:scale-105 transition">
                        <div class="p-6">
                            <h4 class="text-2xl font-semibold">E-Commerce Store</h4>
                            <p class="text-zinc-400 mt-2">Fully responsive React + Tailwind site with cart &amp; checkout</p>
                            <div class="flex gap-3 mt-6">
                                <button class="flex-1 bg-zinc-700 hover:bg-emerald-500 py-3 rounded-2xl text-sm">Live Demo</button>
                                <button class="flex-1 border border-zinc-600 hover:border-white py-3 rounded-2xl text-sm">GitHub</button>
                            </div>
                        </div>
                    </div>
                    <!-- Add 2 more cards similarly -->
                </div>
            </div>

            <!-- Excel -->
            <div class="mb-20">
                <h3 class="text-3xl font-semibold mb-10 flex items-center gap-3"><i class="fa-solid fa-table"></i> Excel Dashboards</h3>
                <div class="grid md:grid-cols-3 gap-8">
                    <div class="bg-zinc-800 rounded-3xl overflow-hidden group">
                        <img src="https://picsum.photos/id/237/600/400" class="w-full h-56 object-cover group-hover:scale-105 transition">
                        <div class="p-6">
                            <h4 class="text-2xl font-semibold">Sales Performance Dashboard</h4>
                            <p class="text-zinc-400 mt-2">Real-time tracking with slicers, charts &amp; VBA automation</p>
                            <button class="mt-6 w-full bg-emerald-500 hover:bg-emerald-600 py-4 rounded-2xl">Download Sample</button>
                        </div>
                    </div>
                    <!-- Add more -->
                </div>
            </div>

            <!-- Graphic Design -->
            <div>
                <h3 class="text-3xl font-semibold mb-10 flex items-center gap-3"><i class="fa-solid fa-palette"></i> Graphic Design</h3>
                <div class="grid md:grid-cols-3 gap-8">
                    <!-- Your images go here - replace src with your files or the ones I generated below -->
                    <div class="bg-zinc-800 rounded-3xl overflow-hidden">
                        <img src="https://picsum.photos/id/180/600/400" class="w-full h-56 object-cover">
                        <div class="p-6">
                            <h4 class="text-2xl font-semibold">Brand Identity Kit</h4>
                            <p class="text-zinc-400 mt-2">Logo, business cards, social templates</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact -->
    <section id="contact" class="py-24">
        <div class="max-w-2xl mx-auto px-6 text-center">
            <h2 class="text-5xl font-bold mb-8">Let's Create Something Amazing</h2>
            <p class="text-xl text-zinc-400 mb-12">Have a project in mind? I'm available for freelance work.</p>
            <a href="mailto:kaseerib60@gmail.com" class="inline-block bg-white text-zinc-900 px-12 py-6 rounded-3xl text-xl font-semibold hover:bg-emerald-400 transition">
                Send me an email
            </a>
        </div>
    </section>

    <footer class="bg-black py-12 text-center text-zinc-500">
        <footer class="bg-black py-12 text-center text-zinc-500">
        © 2026 Ibrahim • Frontend • Excel • Design<br>
        Lagos, Nigeria • 
        <a href="mailto:ibrahim@ibrahimdesigns.com" class="hover:text-emerald-400">kaseerib60@gmail.com</a> • 
        <a href="tel:+2348166342201" class="hover:text-emerald-400">+234 8166342201</a>
    </footer>
        
    <script>
        function toggleMobileMenu() {
            alert("Mobile menu would open here - add your own logic or use Tailwind + Alpine if you want!");
        }
        //Smooth scrolling for navigation links
        document.querySelectorAll('a[href^="#"]').forEach(anchor=>{
            anchor.addEventListener('click',function (e){
                e.preventDefault();
                document.querySelector(this.getAttribute('href')).scrollIntoView({
                    behavior:  'smooth'
                });
            });
        });
        
    </script>
</body>
</html>
