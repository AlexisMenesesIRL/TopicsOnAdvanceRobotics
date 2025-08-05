# Topics on Advance Robotics - Course Website

This repository contains the source code for the official course website for "Teleoperation Robots," an interdisciplinary course for Mechatronics and Telecommunications Engineering students at PUCP.

The website is a single-page, responsive HTML file designed to be hosted on GitHub Pages.

## Project Purpose

The purpose of this website is to provide a central, public-facing resource for prospective and enrolled students. It details the course vision, objectives, structure, lab activities, evaluation methods, and instructor information in an attractive and accessible format.

## File Structure

The project is structured to be simple and easy to manage, especially for hosting on GitHub Pages.

```

TopicsOnAdvanceRobotics/
|
├── README.md          \<-- This file, explaining the project.
|
├── index.html         \<-- The main website file containing all content and styles.
|
└── assets/            \<-- A folder containing all image assets.
|
├── pucp-logo.png
├── hero-background.jpg
├── AlexisMeneses.jpeg
└── DavidChavez.jpeg

```

* **`index.html`**: The single HTML file that contains the entire website. All content, styling (via Tailwind CSS CDN), and scripts are included here.
* **`assets/`**: This directory holds all the images used on the website. It is crucial that the image filenames in this folder exactly match the `src` paths in the `index.html` file.

## Setup and Local Viewing

To view the website on your local machine before deploying, you do not need any complex setup.

1.  **Clone or Download:** Download the entire project folder to your computer.
2.  **Ensure File Structure:** Make sure the `index.html` file and the `assets` folder are in the same main directory.
3.  **Open in Browser:** Simply double-click the `index.html` file. It will open in your default web browser, and you should see the complete website with all images and styles loaded correctly.

## Deployment to GitHub Pages

This project is optimized for free hosting via GitHub Pages.

1.  **Create a GitHub Repository:**
    * Create a new **public** repository on your GitHub account (e.g., `teleoperation-robots-course`).

2.  **Upload Project Files:**
    * In the new repository, click on "Add file" > "Upload files".
    * Drag and drop the `index.html` file and the entire `assets` folder into the upload area.
    * Commit the changes directly to the `main` branch.

3.  **Enable GitHub Pages:**
    * Go to your repository's **Settings** tab.
    * In the left-hand menu, navigate to the **Pages** section.
    * Under the "Build and deployment" section, set the **Source** to "Deploy from a branch".
    * Under "Branch", select `main` and keep the folder as `/ (root)`. Click **Save**.

4.  **Access Your Site:**
    * After a minute or two, GitHub will build and deploy your site. The page will refresh and display a public URL, typically in the format: `https://your-username.github.io/your-repository-name/`.

## Credits

* **Instructors:** Alexis Jose Meneses Carnero, Pastor David Chavez Muñoz
* **Institution:** Pontificia Universidad Católica del Perú (PUCP)
```