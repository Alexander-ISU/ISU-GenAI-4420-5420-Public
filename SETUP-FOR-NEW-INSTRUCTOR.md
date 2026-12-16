# Setting up your own copy of the course site

This is your copy of the ACCT/MIS 4420/5420 course site. It has no videos yet; you add your own. The Canvas buttons already point to your course (133423). **Everything in this repository is public**, so never put answer keys, grader files, student work or grades here. Those go in your private `ISU-GenAI-4420-5420-Private` repository.

## 1. Turn on the website (about 2 minutes)

1. In this repository on github.com, click **Settings**, then **Pages** in the left list.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Under **Branch**, pick **main** and the folder **/ (root)**, then click **Save**.
4. Wait a minute or two. Your site address appears at the top of the Pages screen: `https://alexander-isu.github.io/ISU-GenAI-4420-5420-Public/`.

## 2. Add your videos

1. Make each video from the deck in your private repository's `instructor/` folder (the speaker notes hold the script).
2. Upload each video somewhere students can watch it: an unlisted YouTube video or your university's video platform.
3. Open `assets/config.js` on github.com, click the pencil icon, and paste each video link into `videoUrl`, one line per module. The example in the file shows the format.
4. Students need a transcript. After you record, save each module's transcript as a PDF named `downloads/module-N-video-transcript.pdf` (for example `module-3-video-transcript.pdf`). The site shows the transcript link only once a video link is set. The transcript must match what is said in your video.
5. Jordan, the mentor, is a fictional AI avatar. If you present the videos yourself, change the "Jordan" wording the students see, or keep Jordan and tell students that Jordan is an AI avatar.

## 3. Connect your Canvas course

After you import the Canvas course file into your own Canvas course, paste each module's quiz link and assignment link into `quizUrl` and `submitUrl` in `assets/config.js`. Students use those buttons on the module pages.

## 4. Set your reviewer password (optional)

Reviewer mode lets someone read every step of a module without doing the work (add `?review=1` to a module address). The password that came with this copy is unknown to everyone, so reviewer mode is locked until you set your own:

1. Choose a password. On your computer run `python3 -c "import hashlib;print(hashlib.sha256(('acct4420-review-v1:'+'yourpassword'.lower()).encode()).hexdigest())"` after replacing `yourpassword`.
2. Open `assets/common.js`, find `REVIEW_HASH`, and replace the long value in quotes with the result.

## 5. What to know

- The Module 10 page names the final due date (`module-10.html`, the Deadline paragraph). Change it if your term changes.
- Module pages are written with "this week" in Jordan's voice. Some modules take two weeks on your schedule; that is fine.
- The quick-check answers and the Module 8, 9 and 10 scorers on this site are stored as one-way hashes. Do not copy plain-text answers into this repository.
