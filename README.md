# Woza Helper — Professional Maid & Cleaning Services Website

A sleek, conversion-focused single-page website built for **Woza Helper**, designed to cleanly showcase premium local cleaning services and seamlessly convert visitors into bookings. Optimized for fast delivery and natively hosted on GitHub Pages.

🚀 **Live Demo:** [Insert your GitHub Pages Link Here]

---

## ✨ Features

*   **Modern Hero Section:** A bold, welcoming introduction with dynamic, high-quality imagery welcoming visitors.
*   **Company Profile & Mission:** Dedicated segments that display the brand's identity, core values, and professional standards.
*   **Dynamic Visual Gallery:** A grid showcasing the cleaning team's immaculate standard of work (Kitchens, Living Spaces, and Deep Cleaning details).
*   **Compulsory Booking Form:** A modern dark-mode interactive contact section featuring a booking form with strict, mandatory form fields (*Name, Phone Number, Email, Address, and Day Selector*).
*   **Fully Responsive & Accessible:** Crafted using semantic HTML5 and Tailwind CSS, ensuring pixel-perfect layout fluidly shifting from small mobile devices to massive 4K monitors.

---

## 🛠️ Tech Stack & Architecture

Because this site is built specifically for static hosting platforms like **GitHub Pages**, it requires zero build steps, node modules, or back-end servers to run.

*   **Structure:** Semantic HTML5
*   **Styling & Framework:** [Tailwind CSS](https://tailwindcss.com) (Loaded cleanly via production CDN)
*   **Iconography:** [FontAwesome v6](https://fontawesome.com)
*   **Typography:** Google Fonts (*Plus Jakarta Sans*)

---

## 📬 Form Handling Linkage (Production Hand-off)

The booking form currently utilizes an empty/dummy submission action (`action="#"`). 

To make the form fully functional so the business receives automated notification emails whenever a user submits a booking, update the `action` attribute in `index.html` (around line 125) to link with a free form processor like **Formspree** or **Web3Forms**:

```html
<!-- Example setup using Web3Forms or Formspree -->
<form action="[https://api.web3forms.com/submit](https://api.web3forms.com/submit)" method="POST" class="space-y-5">
    <!-- Keep the inner structure exactly the same -->
</form>
