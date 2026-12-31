
class rukixd {
    constructor() {
        this.name = "Zâna";
        this.age = 22;
        this.location = "🇹🇷 Türkiye";
        this.discord = "xadxaxadx";
        this.discordId = "881574598288760873";
    }

    get stack() {
        return {
            languages: [
                "JavaScript",
                "TypeScript",
                "Python",
                "C++"
            ],

            frontend: [
                "HTML5",
                "CSS3",
                "React",
                "Next.js",
                "Tailwind CSS"
            ],

            backend: [
                "Node.js",
                "Express.js",
                "MongoDB",
                "PostgreSQL",
                "MySQL"
            ],

            tools: [
                "Git",
                "GitHub",
                "VS Code",
                "Figma",
                "Docker"
            ],

            interests: [
                "Web Development",
                "Cybersecurity",
                "UI/UX Design",
                "Game Development"
            ]
        };
    }

    get status() {
        return {
            currently: "Building something awesome.",
            learning: "Always learning new technologies.",
            availability: "Open to collaborations.",
            mindset: "Think. Code. Create. Repeat."
        };
    }

    get projects() {
        return [
            {
                name: "Portfolio",
                description: "My personal developer portfolio.",
                status: "In Development"
            },
            {
                name: "Creative Projects",
                description: "Turning ideas into reality.",
                status: "Ongoing"
            }
        ];
    }

    get socials() {
        return {
            discord: this.discord,
            discordId: this.discordId,
            github: "YOUR_GITHUB_USERNAME",
            website: "YOUR_WEBSITE"
        };
    }

    get stats() {
        return {
            coffeeConsumed: "∞",
            bugsFixed: "404+",
            ideasCreated: "∞",
            motivation: "100%"
        };
    }

    get motto() {
        return "1337 // Code your own reality.";
    }

    introduce() {
        return `
        Hello, I'm ${this.name}!
        Developer from ${this.location}.

        I turn ideas into code
        and code into experiences.

        ${this.motto}
        `;
    }
}

module.exports = rukixd;

