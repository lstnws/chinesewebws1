# chinesewebws1
Chinese Web Worksheet 1

## Firebase setup

The page uses Firebase Authentication (anonymous sign-in), Cloud Firestore, and Firebase AI Logic. In the `chinesewebws1` Firebase project:

1. Enable the **Anonymous** sign-in provider.
2. Create a Cloud Firestore database, select this project with `firebase use --add`, and deploy the included rules with `firebase deploy --only firestore:rules`.
3. Enable Firebase AI Logic and the Gemini Developer API for the project.

The app writes answer documents to `gameAnswers` using the Firestore document ID as `answerId`, with `uid`, `studentNo`, `stage`, `questionId`, `answer`, `isCorrect`, `timeMs`, and server-generated `submittedAt`. It also uses `progress`, `wall`, and `wall3` to retain the existing progress and sentence-wall features. The grading is performed in the browser, so `isCorrect` is not tamper-proof; use a trusted backend if results must be authoritative.
