# Near Synonyms

**An NLP-assisted vocabulary learning app built as a collaborative academic project.**

Near Synonyms helps learners distinguish between words with similar meanings and choose the one that fits a sentence's context. The mobile app combines interactive practice, a timed quiz, and AI-generated explanations.

[Project video and research poster](https://guybenja.github.io/portfolio/#projects) · [Mobile app guide](UI/README.md)

## What the app does

- **Learn:** practice choosing between near-synonyms in example sentences and receive explanations.
- **Play:** complete timed quizzes with difficulty levels and feedback for correct and incorrect answers.
- **Review:** revisit game history, statistics, and profile preferences.

## My contribution

I developed the React Native mobile experience within the project team. My work included:

- Designing the cross-platform UI and navigation between learning, quiz, and profile screens.
- Organizing reusable logic and components, including custom hooks for shared functionality.
- Centralizing API access in a shared service rather than duplicating requests across screens.
- Implementing sound and animation feedback to make the quiz experience more engaging.

The NLP research and model evaluation were collaborative work. The Node.js backend and AWS infrastructure were developed by a teammate.

## Code highlights

| Area | Source |
| --- | --- |
| App entry and authentication | [UI/App.js](UI/App.js) |
| Navigation | [UI/navigation/AppNavigator.js](UI/navigation/AppNavigator.js) |
| Quiz screen and game logic | [GameScreen](UI/screens/GameScreen/GameScreen.jsx) · [Gameplay](UI/GameLogic/Gameplay.js) |
| Learning screen | [LearnScreen](UI/screens/LearnScreen/LearnScreen.jsx) |
| Shared API client | [UI/API/ApiService.js](UI/API/ApiService.js) |
| Quiz result feedback | [EndGamePopup](UI/components/endGamePopup/EndGamePopup.jsx) |

## Technology

- **Mobile:** React Native, Expo, JavaScript, React Navigation, Clerk.
- **Integration:** Axios, REST APIs, OpenAI-assisted explanations.
- **Team backend and research:** Node.js, AWS EC2, Python/NLP and language-model-based sentence scoring.

## Local development

The mobile code is under `UI/`. See the [mobile app guide](UI/README.md) and [package manifest](UI/package.json) for the original development commands and dependencies.

```bash
git clone https://github.com/GuyBenja/NearSynonymsProject.git
cd NearSynonymsProject/UI
npm install
npm start
```

This is a historical project, not a confirmed live service. The app requires compatible Expo tooling, Clerk configuration, and access to external services for its full functionality. A clean end-to-end setup has not been reverified. Do not place private service credentials in a distributed mobile app; production AI requests should be handled through a secure server-side integration.

For a quick walkthrough without configuring services, use the project video and poster linked above.
