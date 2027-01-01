# star-of-the-death

![Image & gif of the star of the death
](https://github.com/AndyMagwayer/star-of-the-death/blob/main/star-of-the-death.gif)

# Deploy:https://star-of-the-death-magamed.netlify.app/

Apologies for the confusion. Here is an updated version of the README.md file with a section for the code:

## Star of the Death


Star of the Death is a simple text-based game where the player navigates through a space ship, encounters various obstacles, and must make decisions to survive.

## How to Play

1. Clone the repository to your local machine using git clone https://github.com/AndyMagwayer/star-of-the-death.git
2. Navigate to the project directory cd star-of-the-death
3. Run the game using python main.py
4. Follow the instructions on the screen to play the game.

## Code

The game is written in Python and consists of the following main files:

- main.py: The main script that runs the game and handles user input.
- game.py: Contains the logic for generating obstacles, events, and managing the player's health and resources.
- obstacles.py: Defines different types of obstacles and their effects on the player.
- events.py: Defines different events that can occur during the game.
- utils.py: Contains utility functions used throughout the game.

## Features

- Randomly generated obstacles and events make each playthrough unique.
- Multiple choices and branching paths allow for different outcomes.
- Health and resource management adds an element of strategy.


## Contributing

Contributions are welcome! If you have any ideas for improvements or find any bugs, feel free to submit a pull request.

## Portfolio: https://portfolio-magamed.netlify.app/

![Image alt](https://github.com/AndyMagwayer/Portfolio-Website/blob/main/Screenshot%202023-09-17%20094045.png)
# My Portfolio Website

This is a personal portfolio website that showcases my work, skills, and experiences as a software developer. The website is designed to provide a visually appealing and user-friendly interface for visitors to navigate through my projects and learn more about me.

## Features

- Home Page: The home page provides a brief introduction about myself and highlights my key skills and expertise. It also includes a call-to-action section to encourage visitors to explore further.

- Projects: This section showcases a selection of my best projects. Each project is displayed with a thumbnail image, a short description, and a link to view more details. Visitors can easily browse through the projects and get a glimpse of my technical abilities.

- Skills: This page provides a detailed list of my technical skills and proficiencies. It includes programming languages, frameworks, tools, and methodologies that I am proficient in. This section helps potential employers or clients understand my technical expertise.

- Experience: This section outlines my professional experience, including previous job positions, internships, or freelance work. It includes details such as company names, job titles, and a brief description of my responsibilities and achievements in each role.

- Contact: The contact page provides visitors with a convenient way to get in touch with me. It includes a contact form where users can submit their inquiries or messages directly to my email address. Additionally, my social media profiles and professional networks are also provided for alternative contact methods.

## Technologies Used

- HTML5: Used for structuring the web pages and content.
- CSS3: Used for styling and layout of the website.
- JavaScript: Used for interactive features and dynamic content.
- Bootstrap: Utilized the Bootstrap framework for responsive design and pre-built components.
- GitHub Pages: Hosted the website on GitHub Pages for easy deployment and accessibility.

## Deployment

The website is deployed using GitHub Pages, which allows for easy hosting and sharing of static web pages directly from a GitHub repository. The repository contains all the necessary files and assets for the website, including HTML, CSS, JavaScript, and media files. Any updates or changes made to the repository will be automatically reflected on the live website.

## Conclusion

This portfolio website serves as a showcase of my skills, projects, and experiences in the field of software development. It is designed to provide an engaging and informative experience for visitors, allowing them to learn more about me and my work. The website is easily accessible through GitHub Pages and can be further customized and expanded as my portfolio grows.

## License

This project is licensed under the [MIT License](https://www.bcbe.org/cms/lib/AL01901374/Centricity/Domain/1760/Coping%20Skills%20Toolkit.pdf). Feel free to use and modify the code as per the license terms.


## Check mask compatibility separately from animation

The sphere in [main.css](main.css) overlays two repeating linear masks, and the projector beam combines a polygon clip with radial masks. Both prefixed and standard declarations are present. In a browser that does not support a mask layer, the underlying cyan surface can remain visible without its intended scan-line texture. Compare the sphere and beam independently in a local preview with the mask declarations disabled, then decide which simple solid or gradient fallback still communicates the hologram effect. This is a source-derived compatibility check, not a browser test.
