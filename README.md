 Meme Generator

A lightweight, interactive React application that allows users to create custom memes by adding top and bottom text to randomly generated meme images.

 🚀 Features

* **Random Meme Generation:** Fetches new meme templates to keep the creativity flowing.
* **Real-time Text Overlays:** Custom inputs for both "Top Text" and "Bottom Text" that update live on the image.
* **Responsive Design:** Styled with a clean, modern interface using the "Karla" font and smooth CSS gradients.
* **Classic Meme Aesthetics:** Uses the iconic "Impact" font with text shadows for that authentic meme look.


 🛠️ Tech Stack

* **React:** For building a declarative and component-based user interface.
* **Vite:** A lightning-fast build tool and development server.
* **CSS3:** Custom styling featuring CSS Grid for the form layout and Flexbox for the header.



 📂 Project Structure

* `App.jsx`: The root component that assembles the page.
* `/components`: Contains the `Header` and `Main` (logic/form) components.
* `index.css`: Global styles, including the specialized `.meme` classes for text positioning.
* `index.jsx`: The entry point for rendering the React application to the DOM.



⚙️ Getting Started

## Prerequisites
Ensure you have **Node.js** installed on your machine.

## Installation
1. Clone or download this repository.
2. Open your terminal in the project folder.
3. Install the dependencies:
   ```bash
   npm install
   ```

### Running the App
Start the development server:
```bash
npm start
```
The app will typically be available at `http://localhost:5173`.

---

## 📝 How to Use
1. Enter your desired text into the **Top Text** and **Bottom Text** input fields.
2. Click the **"Get a new meme image 🖼️"** button to cycle through different popular meme templates.
3. The text will automatically overlay on the image, ready for a screenshot!