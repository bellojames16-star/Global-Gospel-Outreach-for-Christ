<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Global Outreach for Christ</title>

  <!-- SEO Meta -->
  <meta name="description" content="Global Outreach for Christ – Sharing the Gospel around the world through video teachings, worship & community.">

  <!-- Favicon -->
  <link rel="icon" href="favicon.ico">

  <!-- Google Font -->
  <link href="https://fonts.googleapis.com/css2?family=Nunito:wght@300;400;700&display=swap" rel="stylesheet">

  <!-- TailwindCSS (for easy styling)-->
  <script src="https://cdn.tailwindcss.com"></script>

</head>

<body class="bg-white text-gray-900 font-sans">

  <!-- Navigation -->
  <header class="bg-indigo-600 text-white shadow-md">
    <nav class="container mx-auto p-4 flex justify-between items-center">
      <h1 class="text-2xl font-bold">Global Outreach for Christ</h1>
      <ul class="flex gap-6">
        <li><a href="#about" class="hover:underline">About</a></li>
        <li><a href="#videos" class="hover:underline">Videos</a></li>
        <li><a href="#contact" class="hover:underline">Contact</a></li>
      </ul>
    </nav>
  </header>

  <!-- Hero Section -->
  <section class="bg-indigo-100 text-center py-20">
    <h2 class="text-4xl font-bold mb-4">Welcome to Global Outreach for Christ</h2>
    <p class="text-xl mb-6 px-6">Teaching, inspiring, & spreading the gospel to every nation through Christ-centered video messages.</p>
    <a href="https://youtube.com/@globaloutreachforchrist?si=I8HsMdBs5ANVOXZL" target="_blank" class="bg-indigo-600 text-white px-6 py-3 rounded-lg hover:bg-indigo-700 transition">
      Visit Our YouTube Channel
    </a>
  </section>

  <!-- About Section -->
  <section id="about" class="container mx-auto py-16 px-4">
    <h3 class="text-3xl font-bold text-center mb-8">About Us</h3>
    <p class="text-lg text-center max-w-3xl mx-auto">
      Global Outreach for Christ is a faith-based ministry dedicated to sharing the love of Jesus Christ through Scripture-based teachings, worship, and global video outreach. Our mission is to uplift hearts, strengthen faith, and bring hope to every nation.
    </p>
  </section>

  <!-- Videos/Featured -->
  <section id="videos" class="bg-gray-50 py-16">
    <div class="container mx-auto px-4 text-center">
      <h3 class="text-3xl font-bold mb-8">Featured Sermon</h3>
      
      <!-- Embedded YouTube -->
      <div class="aspect-w-16 aspect-h-9 mx-auto max-w-3xl">
        <iframe
          src="https://www.youtube.com/embed?listType=user_uploads&list=globaloutreachforchrist"
          frameborder="0"
          allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
          allowfullscreen
          title="Global Outreach for Christ — Latest Sermons"
          class="w-full h-full rounded-lg"
        ></iframe>
      </div>

      <p class="mt-4 text-sm text-gray-600">Latest video teachings from our channel</p>
    </div>
  </section>

  <!-- Call to Action -->
  <section class="bg-indigo-600 text-white py-12 text-center">
    <h4 class="text-2xl font-bold mb-3">Stay Connected</h4>
    <p class="mb-6">Subscribe to our YouTube channel and follow us for daily encouragement and teachings!</p>
    <a href="https://youtube.com/@globaloutreachforchrist?si=I8HsMdBs5ANVOXZL" target="_blank" class="bg-white text-indigo-600 px-6 py-3 rounded-lg hover:bg-gray-100 transition">
      Subscribe on YouTube
    </a>
  </section>

  <!-- Contact Form -->
  <section id="contact" class="container mx-auto py-16 px-4">
    <h3 class="text-3xl font-bold text-center mb-8">Get in Touch</h3>

    <form class="max-w-lg mx-auto space-y-6">
      <div>
        <label class="block text-sm font-medium">Name</label>
        <input type="text" placeholder="Your name" class="w-full border px-3 py-2 rounded-md focus:outline-indigo-500" required>
      </div>
      <div>
        <label class="block text-sm font-medium">Email</label>
        <input type="email" placeholder="you@example.com" class="w-full border px-3 py-2 rounded-md focus:outline-indigo-500" required>
      </div>
      <div>
        <label class="block text-sm font-medium">Message</label>
        <textarea placeholder="Your message..." class="w-full border px-3 py-2 rounded-md focus:outline-indigo-500" rows="4" required></textarea>
      </div>
      <button type="submit" class="bg-indigo-600 text-white px-6 py-3 rounded-lg hover:bg-indigo-700 transition">Send Message</button>
    </form>
  </section>

  <!-- Footer -->
  <footer class="bg-gray-900 text-gray-300 text-center py-6">
    <p>&copy; 2026 Global Outreach for Christ — All Rights Reserved.</p>
    <p>Follow us on
      <a href="https://youtube.com/@globaloutreachforchrist?si=I8HsMdBs5ANVOXZL" class="text-white font-semibold hover:underline">YouTube</a>
    </p>
  </footer>

</body>
</html>
