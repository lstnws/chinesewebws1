# chinesewebws1
Chinese Web Worksheet 1

## Local image assets

Page images are stored in `assets/` and referenced with relative URLs:

- `assets/bear-and-animal-friends.png` — home illustration and cover backgrounds
- `assets/messy-room.png` — first-stage room illustration
- `assets/class-trip.jpg` — treasure reward photo

Animal action scenes use emoji illustrations because their original image files
are not included in the repository.

## Firestore submission records

The app writes one Firestore document per student activity run:

```text
submissions/{submissionId}
  studentNo: number
  studentUid: string
  studentName: string
  startedAt, submittedAt, updatedAt: Timestamp
  status: "in_progress" | "submitted"
  autoScore, maxAutoScore: number
  teacherScore, maxTeacherScore: number
  totalScore, maxScore: number

submissions/{submissionId}/answers/{answerId}
  stage, questionId, prompt, studentAnswer: string
  correctAnswer: string                 # optional
  isCorrect: boolean                    # optional
  autoPoints, autoMaxPoints: number
  teacherScore, teacherMaxPoints: number
  teacherFeedback: string               # optional
  answeredAt, gradedAt: Timestamp       # gradedAt is optional
  wallId: string                        # optional link to wall or wall3
```

The teacher list reads the 100 latest submission documents. Opening a record
loads its `answers` subcollection; writing-stage answers can be manually scored
and commented on. Existing `wall` and `wall3` documents remain the public class
gallery records and are referenced by `wallId`.

The current teacher PIN is a client-side convenience, not authentication.
Both teacher pages use anonymous Firebase Auth and therefore require Firestore
rules to permit the associated reads and grading writes. Anyone who can access
the public site can bypass the PIN and inspect or change these records. To
enable this deliberately non-private setup, merge this match into the existing
`match /databases/{database}/documents` rules block:

```text
match /submissions/{submissionId} {
  allow read, create, update: if request.auth != null;
  match /answers/{answerId} {
    allow read, create, update: if request.auth != null;
  }
}
```

Because anyone can sign in anonymously, these rules do not provide meaningful
privacy or teacher-only score editing. Use Firebase Auth with a teacher-only
custom claim and restrictive rules before storing private student work or
relying on teacher scores.
