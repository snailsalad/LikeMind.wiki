# Backend Documentation

## Purpose
This document details the configuration and usage of various backend services integrated into the LikeMind app. These services include Authentication, Cloud Functions, Database Security, Metrics/Analytics, and Remote Configuration.

## Authentication
**Purpose**: Configures and manages the authentication system for the app, including the methods used for user authentication and any custom rules or integrations.

#### Authentication Usage

Authentication is used to verify user credentials during the login process and facilitate user account creation.

#### Authentication Methods

* Email/Password: LikeMind uses email/password-based authentication for user account creation and sign-in. This method allows users to register, log in, and manage their accounts securely.

#### Custom Authentication Rules
We have a custom authentication rule to only accept emails that end in `.edu`

## Cloud Functions
**Purpose**: Overview of Cloud Functions used in LikeMind, including their triggers, code, and deployment process.

#### Cloud Function: `matching`

The `matching` function is used as part of our algorithm to calculate a match% to determine how compatible two users are with each other. This score is used to sort user profiles in the match scree.

Function Trigger:

* The function is triggered every time a new profile is created

Cloud Function Code:

```
const functions = require('firebase-functions');
const admin = require('firebase-admin');
const db = admin.firestore();
import { doc, getDoc } from "firebase/firestore";


// To avoid deployment errors, do not call admin.initializeApp() in your code

exports.matching = functions.https.onCall(
  async (data, context) => {
		const userID = data.userID;
    // Write your code below!
    const usersRef = db.collection('users');
    const currentUserRef = doc(db, "users", userID);
    const currentUserSnap = await getDoc(currentUserRef);
    const currentUserInterests = currentUserSnap.get('Interests');
    const usersSnap = await usersRef.where('School', '==', currentUserSnap.get('School')).get();

    let matches = [];

    usersSnap.forEach((doc) => {
      const intersection = currentUserInterests.filter(e => doc.get('Interests').includes(e));
      matches.push(new Match(doc.id, intersection.length));
    });

    // Write your code above!
		return JSON.stringify(matches);
  }
);

function Match(uid, matchVal) {
  this.uid = uid;
  this.matchVal = matchVal;
}
```

## Database Security
The database security rules are set by Flutterflow and Firebase.

Rules:

    Write/read access
    Delete/create access


## Metrics/Analytics
Metric 1 - Net Promoter Score - Stores responses in nps_responses

Metric 2 - Daily Active Users (DAU) - Uses Google Analytics

Metric 3 - Click-Through Rate (CTR) - Use custom events to measure rate of clicks through the Golden Path

Metric 4 - Adoption - New users in Google Analytics

Metric 5 - Retention - Measured in Firebase

Metric 6 - Task Success - Measured in Firebase but requires manual analysis to determine success

## A/B Testing
### Background Color A/B Test:
We set up an A/B Test using Firebase Remote Config and a variable in Flutterflow to change the background color of the app. We have the default background color #F1EFED one variant with hex code #4C4B39EF which we use Firebase to roll out to users to test both background colors.

## Remote Configuration
### Background Color
We use a Remote Configuration variable set up in Firebase to manage the background color on our app. We use the variable backgroundColor in Flutterflow which takes its value from Firebase Remote Config, so that we can easily change our background color quickly when we need to and to conduct A/B Testing.