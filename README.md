# Devopness prototype: sign-up, sign-in and the new Home

This prototype shows the 11 issues of the first delivery working together, from the website to the first deploy. It has only the parts that the issues ask for. The other parts look as they do in the app today.

The forms send no data. The email and the number of steps done stay in the browser tab until you close it.

## How to open it

Start a local server in this folder and open http://localhost:8000/:

```
python3 -m http.server 8000
```

## The path

1. On the website, click "Start for free".
2. Create the account, with email, GitHub or Google. The CAPTCHA shows every time here, so you can see it.
3. Type any 6 digits as the code.
4. On the Home, click the "Next step" card. On each of today's pages, click the option below to finish the step. Then click "Home" in the side bar.

| Step | Click this to finish it |
|---|---|
| 2. Connect your GitHub repository | GitHub |
| 3. Set up the application | From a Git repository |
| 4. Connect your cloud | Digital Ocean |
| 5. Create the server | Digital Ocean |
| 6. Publish your app | Branch |

The prototype skips the rest of each form. After step 6, the Home is today's Home.

"Sign out", in the account menu, opens the sign-in page. Any email and any password work, and the Home opens at the step where you stopped.

## Where each issue is

| Issue | Where |
|---|---|
| 1. "Start for free" | The 2 buttons on the website |
| 2. Spacing and contrast of the forms | `signup/` and `signin/` |
| 3. Phones | `signup/` and `signin/`, below 768 px wide |
| 4. The 6 steps beside the sign-up form | `signup/`, from 1024 px wide |
| 5. The same illustration | `signin/`, from 1024 px wide |
| 6. The path to the first deploy | `home/`, from 1280 px wide |
| 7. Terms before the sign-up | `signup/`, a click on any of the 3 buttons with the box not selected |
| 8. CAPTCHA inside the form | `signup/`, after the terms |
| 9. Messages while the user types | `signup/`: type `admin`, `ana@gmial.com`, or a password with Caps Lock on |
| 10. Valid fields | `signup/`, and the email on `signin/` |
| 11. The switch between the 2 pages | The "Sign in" and "Create an account" links. Firefox 153 shows no movement. |

To open the Home at a step, use `home/?done=<1 to 6>`, with the number of steps done.

## What is a capture

- The website is a capture of Nov 30, 2026. Only "Sign in", "Get started" and the 2 "Start for free" buttons work.
- Today's pages of the app are captures of Nov 28 and 29, 2026, from a test account named "aline". The buttons that lead to another page work. Below 1280 px wide, they show the middle of a form or the left part of a list.
- "Forgot password?" and "Use another method" open the app of today.
- The password and the code pages use the texts that Clerk has today.

## Files

| File | What it is |
|---|---|
| `index.html`, `website/` | The website |
| `signup/`, `signin/`, `auth/` | The sign-up and sign-in pages, in HTML, CSS and JavaScript, minified |
| `home/` | The Home, built with React and the `@devopness/ui-react` components of the `main` branch. See "License" |
| `third-party/` | The licenses of the code that is not mine |

## License

The design, the text and the code that I made for this prototype have no license. The Devopness team can use the images delivered in the issues, and use the rest of this prototype as a reference to implement those issues. Any other use needs my permission.

I am not submitting this prototype (its design, text or code) to the Devopness repository. It is "Not a Contribution", as the Apache License defines it.

`home/home.js` also has components of `@devopness/ui-react`, © 2023 Devopness, under the Apache License 2.0. That license covers only those components. A copy of the license and the notice is in `third-party/devopness-ui-react/`.

It also has open source packages, such as React. Their licenses are in `third-party/NOTICES.txt`.

The Devopness name, logo and original illustrations, and the captures of the website and the app, belong to Devopness.
