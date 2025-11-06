# Backend Documentation

## Purpose
Detail the configuration and usage of various services integrated into the app.

## Authentication
Configuration and usage of Authentication, including the authentication method(s) used (e.g. email/password, Google, Facebook, etc) any custom rules or integrations

## Cloud Functions
Overview of Cloud Functions used, their triggers, code, code documentation, and deployment

## Database Security
Describe database security rules and how/where they are set.

## Metrics/Analytics
Describe how all metrics are collected referring to specific services on the backend (e.g. Firebase Analytics).

## A/B Testing
### Background Color A/B Test:
We set up an A/B Test using Firebase Remote Config and a variable in Flutterflow to change the background color of the app. We have the default background color #F1EFED one variant with hex code #4C4B39EF which we use Firebase to roll out to users to test both background colors.

## Remote Configuration
### Background Color
We use a Remote Configuration variable set up in Firebase to manage the background color on our app. We use the variable backgroundColor in Flutterflow which takes its value from Firebase Remote Config, so that we can easily change our background color quickly when we need to and to conduct A/B Testing.

## Other
List and describe any other services you used (e.g. Firebase messaging)