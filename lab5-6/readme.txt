A single-page static HTML form for registering students. It demonstrates common HTML5 form controls.
Form Fields
Full Name – text input
Roll Number – text input
Password – password input
Gender – radio buttons (Male, Female, Other)
Hobbies – checkboxes (Coding, Music, Sports)
Course – dropdown (B.E. CSE, B.E. ECE, B.E. Mechanical)
Address – textarea (4 rows × 40 columns)
Buttons – Register (submit) and Clear (reset)
Run

Save the code as index.html and open it in any browser. No dependencies needed.

Notes
The form uses method="post" and action="#", so it does not send data anywhere yet. Set action to your server URL to process submissions.
No fields are marked required, so empty submissions are allowed. Add the required attribute to enforce input.
Every input has a matching <label> for accessibility.
Tech

HTML5
