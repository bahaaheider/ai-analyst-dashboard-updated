# Getting Started with Create React App

This project was bootstrapped with [Create React App](https://github.com/facebook/create-react-app).

## Available Scripts

In the project directory, you can run:

### `npm start`

Runs the app in the development mode.\
Open [http://localhost:3000](http://localhost:3000) to view it in your browser.

The page will reload when you make changes.\
You may also see any lint errors in the console.

### `npm test`

Launches the test runner in the interactive watch mode.\
See the section about [running tests](https://facebook.github.io/create-react-app/docs/running-tests) for more information.

### `npm run build`

Builds the app for production to the `build` folder.\
It correctly bundles React in production mode and optimizes the build for the best performance.

The build is minified and the filenames include the hashes.\
Your app is ready to be deployed!

See the section about [deployment](https://facebook.github.io/create-react-app/docs/deployment) for more information.

### `npm run eject`

**Note: this is a one-way operation. Once you `eject`, you can't go back!**

If you aren't satisfied with the build tool and configuration choices, you can `eject` at any time. This command will remove the single build dependency from your project.

Instead, it will copy all the configuration files and the transitive dependencies (webpack, Babel, ESLint, etc) right into your project so you have full control over them. All of the commands except `eject` will still work, but they will point to the copied scripts so you can tweak them. At this point you're on your own.

You don't have to ever use `eject`. The curated feature set is suitable for small and middle deployments, and you shouldn't feel obligated to use this feature. However we understand that this tool wouldn't be useful if you couldn't customize it when you are ready for it.

## Learn More

You can learn more in the [Create React App documentation](https://facebook.github.io/create-react-app/docs/getting-started).

To learn React, check out the [React documentation](https://reactjs.org/).

### Code Splitting

This section has moved here: [https://facebook.github.io/create-react-app/docs/code-splitting](https://facebook.github.io/create-react-app/docs/code-splitting)

### Analyzing the Bundle Size

This section has moved here: [https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size](https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size)

### Making a Progressive Web App

This section has moved here: [https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app](https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app)

### Advanced Configuration

This section has moved here: [https://facebook.github.io/create-react-app/docs/advanced-configuration](https://facebook.github.io/create-react-app/docs/advanced-configuration)

### Deployment

This section has moved here: [https://facebook.github.io/create-react-app/docs/deployment](https://facebook.github.io/create-react-app/docs/deployment)

### `npm run build` fails to minify

This section has moved here: [https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify](https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify)

# AI Analyst Dashboard

A modern dashboard for visualizing AI-generated insights with interactive features, dark mode, and Gemini AI chat integration.

## Project Overview
This dashboard displays AI-generated insights with color-coded confidence scores (green >80%, yellow 60-80%, red <60%), source tags (PDF, SQL, Web), and a persistent pinning system. Users can filter high-confidence insights, add custom insights, and chat with an AI assistant.

## How I Built It

### 1. **React with Functional Components**
I used React functional components with hooks for everything. Each component does one thing:
- `InsightCard` - Shows a single insight
- `PinnedSidebar` - Manages pinned items
- `FloatingAssistant` - Provides helpful tips
- `ChatBox` - Handles AI conversations

### 2. **Custom Hook for Data (useInsights)**
I created a custom hook to handle all the data logic in one place:
```jsx
const { insights, pinnedInsights, loading, togglePin } = useInsights();

3. State Management
I kept it simple with useState and useEffect. No Redux needed because:

Data flows in one direction

Components are well organized

Custom hooks share logic between components

4. Styling with Tailwind CSS
I chose Tailwind because:

Fast development with utility classes

Easy dark mode with dark: prefix

Consistent spacing and colors

Responsive design works out of the box

Mock API Service
// Returns data after 1.5 seconds (like a real API)
const data = await mockApi.fetchInsights();

Gemini AI Integration
The chat uses Google's Gemini AI:

Service layer keeps AI logic separate from UI

Falls back to smart responses if API key is missing

Injects dashboard data into prompts for context-aware answers

Pin System
Pinned insights stay in the sidebar even when filters change:
// Pinned items stored separately from filtered insights
const [pinnedInsights, setPinnedInsights] = useState([]);

Modal Design
All modals (add insight, view details, stats) use the same animation pattern:

Zoom in when opening

Zoom out when closing

Blurred background for focus

Floating Assistant
I added a friendly robot character that:

Stays in the bottom right corner

Shows helpful tips every 30 seconds

Waves when you hover over it

Makes the app feel more alive

Error Handling
The app handles errors gracefully:

Shows skeleton loaders while fetching

Displays error messages with retry buttons

Falls back to cached data when possible

src/
├── components/          # All UI components
│   ├── InsightCard.jsx
│   ├── PinnedSidebar.jsx
│   ├── FloatingAssistant.jsx
│   ├── ChatBox.jsx
│   ├── AddInsightModal.jsx
│   └── ...
├── hooks/               # Custom hooks
│   └── useInsights.js
├── services/            # API services
│   ├── mockApi.js
│   └── geminiService.js
├── App.jsx             # Main app
└── index.js            # Entry point

How Data Flows
App loads → useInsights hook fetches data from mockApi

User sees → Loading skeletons then actual data

User clicks pin → Updates pinnedInsights state, sidebar updates

User toggles filter → Recalculates which insights to show

User adds insight → New insight goes to top of list

User chats → Message goes to Gemini, response appears

Design Decisions I Made
Why no TypeScript?
The challenge said "Do not use any types" so I kept it simple with JavaScript.

Why Tailwind over regular CSS?
Faster to write

Dark mode is built-in

No naming conflicts

Easy responsive design

Why custom hooks?
I wanted to keep the data logic separate from the UI. If I need to change how data works, I only edit one file.

Why the floating assistant?
I wanted to add something fun that also helps users. It gives tips, reacts to mouse, and makes the dashboard feel more interactive.

Responsive Design
Mobile: 1 column, stacked layout

Tablet: 2 columns for insights

Desktop: 3 columns with sidebar

I used Tailwind's grid system so it just works.

Environment Variables
REACT_APP_GEMINI_API_KEY=your-key-here
