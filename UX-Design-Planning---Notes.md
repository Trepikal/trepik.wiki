## Notes (courtesy of Apple's guidelines)
### Launch Screen
- Fast
- Seamless
- Doesn't draw attention
- No User demands - meant to be a confidence booster, not an interaction promoter

### Onboarding
- Not just for new users, but returning ones too. 
- Always leave the option for the fastest possible onboarding - only the most absolutely mandatory steps should be mandatory. 
- That said, some folks will want more help than others, so make sure in-depth tutorials are accessible as well. 

### Loading
- Loading should always present itself to the user; if loading doesn't appear, the user will assume the page is frozen. 
- Lazy load or placehold; Yeah, some data takes more time to fetch than others, but put what can be put on the page. 
- Add fun stuff to loading screens; the old Sims solution. 

### Modals / pop-ups
- Use them only when you gotta
- Essential information, preferably actionable. 
- Short and sweet. 
- _Always_ dismissable. 
- Don't destroy modals with user input without double-prompting the user; losing a form often means the form won't get done again. 
- Modal should match app.

### Navigation
- The mall map: Make clear where everything is and where the user is. 
- Paths should be predictable and easy-to-follow. 
- Touch gestures are a nice idea. 

### Requesting Permission
- Only do this when you really need it. 
- Explain why you're asking. 
- Request permission at launch only when that's a complete necessity.
- Use the system-provided alert. 

### Settings
- Infer what you can (this one is kinda funny. Basically, things you need for app configuration, you ought to ask for them as seamlessly as possible--the example being, instead of prompting a user for their zip, request their location. If they say no, you can fall back.) Settings should customize an app; they shouldn't be essential to the app's functionality. 
- Prioritize: Frequently used should go up to the top, while really niche settings can fall to the bottom. 

### Authentication
- If you don't use Apple SSO, use Password AutoFill.
- Delay sign-in as long as you can. (this will not be an option for us)
- Explain the benefits of signing up
- minimize data entry by showing appropriate keyboard (eg, if field is email, show the email keyboard) 
- If possible, support biometric auth
- Offer a single auth path, but include others if the user doesn't want to use the first one. 
- Initiate auth only in response to user action. 
- Check device compatibility to promote the proper auth. 
- Don't use icons to identify auth features; just be declarative and name the auth method every step of the way.

### Forms
- Make forms as easy as possible. 
- Get as much info as you can w/o user input. 
- Provide smart defaults. 
- Be lean about required values. 
- Validate on the fly instead of at the end. 
- Use placeholders.

### Feedback
- Ask unobtrusively. 

### Haptics
- Might be cool when logging miles or thresholds... Otherwise, not gonna use too many of them. 

### Notifications
- Succinct
- Impersonal 
- Avoid sending multiples

### Asking for a rate
- I don't think we should do this right away. 

### Layout
- Ensure primary content is clear at its default size.
- Consistent appearance. 
- Heavy = important
- Portrait + Landscape
- Get ready for text-size changes. 

### Color
- Use judiciously
- Use complementary
- Limit number
- Choose one color to indicate interactivity, and use it only for interactive elements. 
- Make sure to test colors in high contrast / colorblind / True Tone
- Test color scheme under a variety of lighting conditions - an app that looks good in a dark room may be illegible in full sunlight.
- Have dark mode and test its appearance. 

### Phrasing
- Use familiar words and phrases. 
- Keep text clear and concise. 
- Avoid "we, our, me, and my." Apple says they're patronizing... I'd never heard this but it's interesting. 
- Go for informal and friendly. 
- Don't tell jokes. 

### Fonts
- If you use a custom font, make sure it can be reset to a system default for users who cannot read it. 

### Navigation Bars
- No breadcrumbs
- Should ideally only include 1) title of current view, 2) back button, and maybe 3) a control to manage the view's contents. 

### Search bars
- use the built in search bar where possible; it's expected.
- have a clear button.
- have a cancel button when needed.
- Give hints / a placeholder to denote function

### Tab bar
- Use for navigation
- Max of 5
- Don't ever hide or disable

### Buttons
- Use verbs.
- Use title case
- Keep short
- Add border or bg only when necessary