# Qualtrics-Canvas CSV Helper

If a survey counts for credit, you need to know who finished. This small page helps you give every student a personal Qualtrics link tied to their Canvas ID, then turns the responses into a file you can import into the Canvas gradebook. Nobody types their name, and you don't have to match answers to your roster by hand.

The whole method is explained here: [dar.ren/posts/qualtrics-canvas-bridge](https://dar.ren/posts/qualtrics-canvas-bridge)

## Your files stay on your computer

It's one HTML file that runs in your browser. It's set to block all network connections, so nothing you open in it gets uploaded anywhere. There's nothing to install and no account to sign in to.

## Get it

1. Click the green **Code** button on this page, then **Download ZIP**, and unzip it.
2. Double-click `index.html`. It opens in your browser.

## How it works

1. **Make a Qualtrics contact file.** In Canvas, export your gradebook (Grades, then Export). Pick that file in the page and download the contact file. It has each student's name, email, and Canvas ID. If your gradebook export has usernames instead of emails, type your school's email domain first.
2. **Send the survey.** In Qualtrics, add the contact file as a contact list and send the survey to that list by email. Each student gets a personal link.
3. **Make a Canvas import file.** In Qualtrics, download the responses as a CSV. Pick it in the page along with the same gradebook export. Choose the assignment and the points, then download the import file.
4. **Import it into Canvas.** Go to Grades, then Import. Canvas shows you every change before anything is saved.

## What it does and doesn't do

- It only counts responses marked Finished. Preview and test responses are skipped.
- It only changes the one assignment you pick. Students who haven't finished keep the grade they already have.
- By default, it won't change a grade that's already entered. You can turn that off.
- It tells you about any finished response that doesn't match a student in your gradebook.
- It doesn't grade anything. It gives completion credit, and you look over and approve every change in Canvas.

## Tips that saved me time

- In Canvas, set the assignment to **No Submission**, not Not Graded. A Not Graded assignment won't keep a grade.
- Qualtrics blocks repeat messages. Send the same message to the same person within about 12 hours and it goes nowhere, with no error.
- A copied survey keeps its old availability dates, and every email fails quietly. Check the dates after you copy a survey.

## Try it first

The `examples` folder has a made-up gradebook export and a made-up Qualtrics responses file. Open both in the page to see how it works before you use real student files.

## Before you use it

Check your school's rules on student data, and use the Qualtrics account your school gives you. If your campus has Qualtrics' official Canvas integration turned on, use that instead.

This is my own tool. It isn't made by or supported by Qualtrics or Instructure.

## License

MIT. See [LICENSE](LICENSE).
