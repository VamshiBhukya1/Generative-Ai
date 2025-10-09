AI Assignment App



A simple web application built with Flask that leverages generative AI to create study assignments on user-specified topics and evaluate student submissions. Perfect for educators, students, or anyone looking to streamline learning and assessment workflows.
🚀 Features

Assignment Generation: Input a topic (e.g., "Effective Study Habits") and get a ready-to-use assignment with 3 thoughtful questions.
AI-Powered Evaluation: Submit a student answer and receive instant feedback, a score out of 5, and a detection flag for AI-generated content.
Responsive Design: Clean, modern UI that works on desktop and mobile devices.
Easy Deployment: Quick setup with Flask; deploy to Heroku, Vercel, or any Python-compatible host.
Extensible: Built-in Jinja2 templating for easy customization of outputs.

📋 Prerequisites

Python 3.8 or higher
pip (Python package manager)
Basic knowledge of running a Flask app

🛠️ Installation


Clone the Repository:
textgit clone https://github.com/yourusername/ai-assignment-app.git
cd ai-assignment-app


Create a Virtual Environment (recommended):
textpython -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate


Install Dependencies:
textpip install -r requirements.txt
Note: The requirements.txt should include:
textFlask==2.3.3
openai==1.3.0  # Or your preferred AI API client


Set Environment Variables:
Create a .env file in the root directory:
textOPENAI_API_KEY=your_openai_api_key_here
FLASK_ENV=development


Run the App:
textflask run
Open http://127.0.0.1:5000 in your browser.


🎯 Usage
Generating an Assignment

Navigate to /generate.
Enter a topic (e.g., "Climate Change Impacts").
Click "Generate" to receive a set of questions.

Evaluating an Assignment

Go to /evaluate.
Paste the student's answer into the textarea.
Submit for AI-driven feedback, score, and AI detection.

Example Output:

Feedback: Detailed, constructive comments.
Score: 3.5/5 (based on relevance, depth, and originality).
AI Generated: Yes/No (using heuristics or API checks).

🤖 AI Integration
This app uses OpenAI's GPT models (or similar) for:

Generation: Prompt engineering to create balanced, educational questions.
Evaluation: Rubric-based scoring with natural language processing for feedback and plagiarism/AI detection.

Customize prompts in app.py to fine-tune behavior.
📁 Project Structure
textai-assignment-app/
├── app.py              # Main Flask application
├── templates/          # HTML templates
│   ├── index.html
│   ├── generate.html
│   └── evaluate.html
├── static/             # CSS/JS (if external)
│   └── style.css
├── requirements.txt    # Dependencies
├── .env                # Environment variables (gitignored)
└── README.md           # You're reading it!
🧪 Testing
Run unit tests with:
textpip install pytest
pytest tests/
Note: Add a tests/ folder with sample tests for routes and AI responses.
🔧 Contributing

Fork the repo.
Create a feature branch (git checkout -b feature/amazing-feature).
Commit changes (git commit -m 'Add amazing feature').
Push to the branch (git push origin feature/amazing-feature).
Open a Pull Request.

We welcome bug reports, feature requests, and pull requests! See CONTRIBUTING.md for details.
⚠️ Limitations

Relies on external AI APIs (e.g., OpenAI) – costs may apply for heavy usage.
AI detection is probabilistic; not foolproof.
For production, add authentication, rate limiting, and error handling.

📄 License
This project is licensed under the MIT License - see the LICENSE file for details.
🙏 Acknowledgments

Built with Flask.
AI powered by OpenAI.
Inspired by educational tools like Duolingo and Khan Academy.
