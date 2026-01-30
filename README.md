# The Office Trivia Quiz 🎬

A beautifully designed, interactive trivia quiz application for fans of "The Office" TV show. Built with vanilla JavaScript, featuring smooth animations, customizable quiz settings, and a polished user experience.

![License](https://img.shields.io/badge/license-MIT-green)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![No Dependencies](https://img.shields.io/badge/dependencies-0-brightgreen)

## ✨ Features

### 🎯 Core Functionality
- **Custom Question Upload** - Load your own trivia questions from `.txt` files
- **Smart Answer Feedback** - Instant visual feedback with color-coded correct/incorrect indicators
- **Progress Tracking** - Real-time progress bar and statistics display
- **Results Analysis** - Detailed breakdown with expandable question review

### ⚙️ Customization Options
- **Randomize Questions** - Shuffle question order for variety
- **Randomize Answers** - Mix up answer options (A, B, C, D)
- **Toggle Feedback** - Practice mode without immediate answer reveals
- **Limit Questions** - Create shorter quizzes (e.g., quick 5-question drills)

### 🎨 Design & UX
- **The Office Theming** - Dunder Mifflin blue color scheme with Dundie gold accents
- **Smooth Animations** - Professional fade-in, slide-in, and micro-interactions
- **Fully Responsive** - Works perfectly on mobile, tablet, and desktop
- **Loading States** - Elegant spinners and transition effects

### 📊 Advanced Features
- **Filter Results** - View all questions or only incorrect ones
- **Expandable Review** - Click any question to see all answer options
- **Built-in Help** - Comprehensive file format guide with examples
- **Sample Generator** - Download pre-made question file to get started

## 🚀 Quick Start

### Option 1: Try It Now
1. Download or clone this repository
2. Open `index.html` in any modern web browser
3. Upload `sample-questions.txt` to start playing immediately

### Option 2: Create Your Own Quiz
1. Create a `.txt` file following the [format specification](#question-file-format)
2. Open `index.html` in your browser
3. Upload your custom question file
4. Configure settings and start your quiz

## 📝 Question File Format

Create a plain text file (`.txt`) with the following format:

```
Q: What is Michael Scott's middle name?
A: Gary
B: Kurt
C: Jeffrey
D: Richard
ANSWER: A

Q: What company buys Dunder Mifflin?
A: Staples
B: Sabre
C: Michael Scott Paper Company
D: Vance Refrigeration
ANSWER: B
```

**Requirements:**
- Each question starts with `Q:`
- Four answer options labeled `A:`, `B:`, `C:`, `D:`
- Correct answer indicated with `ANSWER:` followed by the letter
- Blank line between questions

**Pro Tip:** Click "📄 File Format Help" in the app to download a sample file!

## 🎮 How to Use

1. **Upload** - Choose your question file
2. **Configure** - Set randomization, feedback, and question limits
3. **Play** - Answer questions and watch your progress
4. **Review** - Analyze results and learn from mistakes
5. **Retry** - Start a new quiz with different settings

## 🛠️ Technology Stack

- **HTML5** - Semantic markup and structure
- **CSS3** - Animations, gradients, flexbox, and responsive design
- **Vanilla JavaScript (ES6+)** - Zero dependencies, pure JavaScript
- **FileReader API** - Client-side file processing
- **Blob API** - Dynamic sample file generation

**No Build Process Required** - Just open `index.html` in a browser!

## 🔒 Security Features

- **Content Security Policy (CSP)** - Prevents script injection attacks
- **Client-side Only** - No server, no backend vulnerabilities
- **Zero Dependencies** - No supply chain attack surface
- **XSS Prevention** - Uses `.textContent` instead of `.innerHTML`
- **Safe localStorage** - No sensitive data storage

## 🌐 Browser Compatibility

Works in all modern browsers:
- ✅ Chrome/Edge (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

> **Note:** Internet Explorer is not supported (uses ES6+ features)

## 📂 Project Structure

```
office-trivia/
├── index.html              # Main application (single-file architecture)
├── sample-questions.txt    # Example questions to get started
├── README.md              # This file
├── LICENSE                # MIT License
├── .gitignore            # Git ignore rules
└── docs/                 # Documentation
    └── implementation-plan.md
```

## 🎯 Use Cases

### For Fans
- Test your knowledge of "The Office"
- Challenge friends and family
- Learn fun facts about the show

### For Educators
- Create custom quizzes for any subject
- Use as a template for educational content
- Adapt for classroom trivia games

### For Developers
- Study clean vanilla JavaScript patterns
- Learn CSS animations and micro-interactions
- Example of single-file web applications
- Reference for FileReader and Blob APIs

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. **Report Bugs** - Open an issue describing the problem
2. **Suggest Features** - Share ideas for improvements
3. **Submit Pull Requests** - Fix bugs or add features
4. **Share Questions** - Create and share trivia question files

See [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

## 📜 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Inspired by "The Office" (US) TV series
- Built as a demonstration of modern vanilla JavaScript techniques
- Designed with accessibility and user experience in mind

## 📸 Screenshots

### Upload Screen
Clean, intuitive interface with built-in help documentation

### Quiz Interface
Smooth animations and real-time progress tracking

### Results Screen
Detailed analysis with expandable question review and filtering options

## 🎓 Learning Resources

For developers interested in how this was built:
- **Implementation Plan** - See `docs/implementation-plan.md` for the complete 10-phase development roadmap
- **Code Comments** - The JavaScript code includes detailed inline comments
- **CSS Architecture** - Study the animation system and responsive design patterns

## 💡 Customization Ideas

### Speed Drill Mode
- Randomize Question Order: ✅
- Show Immediate Feedback: ❌
- Number of Questions: 10

### Learning Mode
- Randomize Question Order: ❌
- Show Immediate Feedback: ✅
- Number of Questions: ALL

### Challenge Mode
- Randomize Question Order: ✅
- Randomize Answer Options: ✅
- Number of Questions: Custom

## 🐛 Known Limitations

- No keyboard shortcuts (enhancement opportunity)
- No accessibility features (ARIA labels could be added)
- No session recovery if browser closes
- Requires internet for initial load

These are intentional scope limitations. Pull requests for enhancements are welcome!

## 📞 Support

- **Issues**: [GitHub Issues](https://github.com/shrimpy8/office-trivia/issues)
- **Discussions**: [GitHub Discussions](https://github.com/shrimpy8/office-trivia/discussions)

## 🌟 Show Your Support

Give a ⭐️ if you enjoyed this project!

---

**Built with ❤️ for fans of The Office**

*That's what she said.*
