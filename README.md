# AI Evals Tutorial - Learn to Build Evaluations for AI Systems

An interactive learning platform for AI practitioners to master building effective evaluations (evals) for AI systems and applications.

**Two Ways to Learn:**
- 🖥️ **Web App** - Modern browser interface with live code editor
- 💻 **CLI App** - Terminal-based interactive tutorial

## What You'll Learn

- **Eval Fundamentals**: Understanding what evals are and why they matter
- **Eval Types**: Unit evals, integration evals, end-to-end evals, and regression tests
- **Metrics & Scoring**: Accuracy, precision, recall, custom metrics, LLM-as-judge
- **Dataset Design**: Creating effective test datasets and edge cases
- **Best Practices**: CI/CD integration, versioning, monitoring production performance

## Quick Start

### Option 1: Web App (Recommended)

```bash
# Navigate to web app
cd web-app

# Install dependencies
npm install

# Set up API key
cp .env.example .env
# Edit .env and add your ANTHROPIC_API_KEY

# Start the web app
npm run dev

# Open http://localhost:3000 in your browser
```

### Option 2: CLI App

```bash
# Install dependencies (in root directory)
npm install

# Run the interactive terminal tutorial
npm start

# Or run example evals directly
npm run eval:examples

# Or run your own custom evals
npm run eval:custom
```

## Project Structure

```
├── src/
│   ├── tutorials/          # Interactive tutorial modules
│   ├── examples/           # Example eval implementations
│   ├── exercises/          # Hands-on exercises
│   ├── framework/          # Eval framework utilities
│   └── app.tsx            # Main tutorial application
├── evals/                  # Your eval implementations
├── datasets/              # Test datasets
└── docs/                  # Extended documentation
```

## Features

### Web App Features
- 🎓 **Interactive Tutorials**: 3 progressive modules with 9 sections
- 💻 **Live Playground**: Code editor with real-time eval execution
- 📋 **Example Browser**: 4 complete examples with results
- 📚 **Documentation**: Comprehensive guides and references
- 🌙 **Dark Mode**: Beautiful UI with dark mode support
- 📱 **Responsive**: Works on desktop, tablet, and mobile

### CLI App Features
- 🎓 **Interactive Menu**: Terminal-based tutorial system
- 🧪 **Example Evals**: Real-world evaluation examples
- 💪 **Hands-on Exercises**: Practice building evals
- 📊 **Result Visualization**: View eval results and metrics
- 🚀 **Production Ready**: Learn to integrate evals into CI/CD

## Tutorial Modules

1. **Introduction to Evals** - Why evals matter and common pitfalls
2. **Basic Eval Patterns** - Assert-based testing for AI outputs
3. **LLM-as-Judge** - Using AI to evaluate AI outputs
4. **Dataset Creation** - Building diverse, representative test sets
5. **Advanced Metrics** - Beyond accuracy: semantic similarity, factuality
6. **Regression Testing** - Preventing regressions across model versions
7. **Production Monitoring** - Online evals and A/B testing

## Contributing

Feel free to add your own eval examples and exercises!

## License

MIT
