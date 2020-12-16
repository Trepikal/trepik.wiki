# Page Objective
Discussion of mobile techs, tradeoffs, links to relevant articles, and an overall decision. 


## The Notes
Per https://www.geeksforgeeks.org/top-10-mobile-application-development-frameworks-in-2020/ :

- Should we consider a hybrid approach to get a mobile app and a web app done simultaneously? 
- Mentions Xamarin, Ionic, Mobile Angular. I won't use Angular because I don't know it, and it's so bulky that I have to assume it'll slow me down. Xamarin is .Net, same deal. Ionic could be interesting.

## The Lineup 
### 1. React Native
#### Benefits
- Reusable Code
- Cost Effective
- Reusable Components
- Hot Deployment Features
- Easy to Maintain
#### Drawbacks
### 2. Flutter
#### Benefits
- Hybrid dev web/native/desktop at once
- Fast
- Flexible UX 
- Widget Support 
- Material Design build in (could be a drawback)
#### Drawbacks
### 3. NativeScript
#### Benefits
- Android & iOS from one code base
- Performative
- Can use Vue.js or TS
- Reusability
- Backend Support

To me, there are two main competitors: React Native, and Flutter. 
- Both are fast
- Both are quick to develop
- Both are well-maintained 
- Both are cross-platform

React Native uses JS, and weknowdat. Flutter uses Dart. Wedontknowdat. Point RN.

Flutter communicates directly with Native modules through it's Skia components, whereas RN sometimes needs to bridge the gap with JS. Don't fully understand, but I do know it slows down performance. Point Flutter.

Per https://nevercode.io/blog/flutter-vs-react-native-a-developers-perspective/, Flutter has better CI/CD. RN is more established and older, but a lot of what it does is contingent upon being used by seasoned mobile developers and React programmers. 

Flutter provides easy CI/CD. We have to learn dart, but it's OOP and not too dissimilar from JS. Flutter has DevOps built in, which is really nice when we don't have a DevOps branch because I don't know a lick about DevOps. 

Most of all, Flutter can dovetail with other Firebase technologies, and I bet the implementation path is really straightforward. I think that's the winner for our use case, just as soon as we know Firebase will do what we're looking for. 