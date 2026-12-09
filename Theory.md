# HTML 
## 1 Introduction to Websites and Web devlpoment
## Websites

A website is a group of web pages available on the internet.
### Examples:
1 Google
2 YouTube
3 Amazon
### Uses of Websites
A To get information.
 B To learn online.

C To buy and sell products.
D To watch videos.
E To communicate with people.
### Types of Websites
 Educational Website – Used for learning.
Business Website – Used to share business information.
Shopping Website – Used to buy products.
Social Media Website – Used to connect with people.
News Website – Used to read news.
## Web Devloment
Web development is the process of creating websites and web applications.
It helps us build websites that people can use on the internet.
Types of Web Development
1. ### Frontend Development
Frontend is the part of a website that users can see and use.
Example: Buttons, images, text and menus.
2. ### Backend Development
Backend works behind the website. It manages data and website functions.
Example: Login system and database.
3. ### Full Stack Development
Full Stack Development includes both frontend and backend development.
Technologies Used in Web Development
### HTML – It creates the structure of a website.
### CSS – It makes the website look beautiful.
### JavaScript – It makes the website interactive.
### Bootstrap – It helps to design websites easily.
#### Importance of Web Development
It helps to create websites.
It helps businesses grow online.
It provides information to users.
It makes online work easier.
### Conclusion
Web development is used to create useful and attractive websites.
## 2 HTML Document Structure
HTML is used to create the structure of a web page.
Every HTML page has a basic structure.
### Basic Structure of HTML
((<!DOCTYPE html>
<html>
<head>
    <title>My First Website</title>
</head>
<body>
    <h1>Welcome to My Website</h1>
    <p>This is my first web page.</p>
</body>
</html>)
Explanation of HTML Tags-
(<!DOCTYPE html> – It tells the browser that this is an HTML5 document.
<html> – It is the main tag of an HTML page.
<head> – It contains information about the web page.
<title> – It sets the page title.
<body> – It contains the visible content of the page.
<h1> – It is used for the main heading.
<p> – It is used to write a paragraph.))
Conclusion-
HTML document structure helps us create a web page in a proper way.
### 3 Elements,Atributes and headings
# Elements
HTML elements are the basic building blocks of an HTML webpage. They are used to create headings, paragraphs, images, links, tables, lists, etc.
 Syntax of HTML Elememts:
 <tagname>Content</tagname> 
 Example
 <h1>Welcome to my website.</h1>
 <P>This is my first webpage.</p>
 Types of HTML Elements
1. Paired Elements
These elements have both opening and closing tags.
Examples:<h1>Hello</h1>
<p>Welcome</p>
<b>Bold Text</b>
2. Empty Elements
These elements do not need closing tags.
Examples:
<br>
<hr>
<img src="photo.jpg">
3. Common HTML Elements
Element Use
<html> Defines an HTML document
<head> Contains page information
<title> Sets webpage title
<body> Contains visible content
<h1> to <h6> Creates headings
<p> Creates paragraph
<br> Adds a line break
<hr> Adds a horizontal line
<b> Makes text bold
<img> Adds an image
<a> Creates a link
Example of HTML Elements
(<!DOCTYPE html>
<html>
<head>
    <title>My Website</title>
</head>
<body>

    <h1>Welcome</h1>
    <p>This is my first website.</p>
    <b>Hello Students</b>

</body>
</html>)
## Attributes
 HTML attributes are used to provide extra information about HTML elements.
Syntax <tagname attribute="value">Content</tagname>
Example <a href="https://www.google.com">Google</a>
Here:
<a> – HTML element
href – Attribute
Google link – Attribute value
## Common HTML Attributes and uses

id -Gives a unique identity to an element
class- Groups elements for styling
href -Specifies a link
src- Specifies image source
alt- Provides image description

width- Sets width
height- Sets height
style- Adds CSS styling
title- Gives extra information
target- Specifies where to open a link
## Headings
HTML headings are used to define titles and subtitles on a webpage. HTML provides six heading levels, from <h1> to <h6>.

### HTML Heading Tags
<h1>Main Heading</h1>
<h2>Subheading</h2>
<h3>Third-Level Heading</h3>
<h4>Fourth-Level Heading</h4>
<h5>Fifth-Level Heading</h5>
<h6>Sixth-Level Heading</h6>
Heading Levels Explained



<h1>

Main heading

<h2>

Major section

<h3>

Subsection

<h4>

Smaller subsection

<h5>

Minor heading

<h6>

Lowest-level heading

Example of HTML Headings
<!DOCTYPE html>
<html>
<head>
    <title>HTML Headings</title>
</head>
<body>

    <h1>Welcome to HTML</h1>
    <h2>Introduction</h2>
    <h3>What is HTML?</h3>
    <h4>HTML Elements</h4>
    <h5>HTML Tags</h5>
    <h6>HTML Attributes</h6>

</body>
</html>
Important Points
HTML headings range from <h1> to <h6>.

<h1> is the most important heading.

<h6> is the least important heading.
## 4 Paragraphs,lists,links and images
### Paragraphs
HTML Paragraphs
Definition: A paragraph in HTML is used to write a block of text or information on a webpage.

The <p> tag is used to create a paragraph in HTML.

The </p> tag is used to close a paragraph.

Browsers automatically add some space before and after each paragraph.

We can create multiple paragraphs on a webpage.


Syntax:

<p>This is a paragraph.</p>
Example:

<!DOCTYPE html>
<html>
<body>

<h1>My Introduction</h1>

<p>My name is Rahul.</p>

<p>I am a student.</p>

</body>
</html>
Important Points:

<p> is a paired tag.

It is a block-level element.

Each paragraph starts on a new line.

It is used to organize text on a webpage.
## lists
HTML Lists are used to display related items in an organized way on a webpage.

HTML provides three types of lists:

1 Ordered List

2 Unordered List

3 Description List

## Ordered List (<ol>)
An ordered list displays items in a sequence or order.

Items are displayed using numbers or letters.

The <ol> tag is used to create an ordered list.

The <li> tag is used to define list items.
<html>
<body>

<h2>My Subjects</h2>

<ol>
    <li>English</li>
    <li>Hindi</li>
    <li>Maths</li>
</ol>

</body>
</html>
## Unordered List (<ul>)
An unordered list displays items without any particular order.

Items are displayed using bullets (•).

The <ul> tag is used to create an unordered list.

The <li> tag is used to define list items.
<ul>
    <li>Apple</li>
    <li>Mango</li>
    <li>Banana</li>
</ul>
##Description List (<dl>)
A description list is used to display terms and their descriptions.

The <dl> tag defines the description list.

The <dt> tag defines the term.

The <dd> tag defines the description of the term.

Example:

<dl>
    <dt>HTML</dt>
    <dd>HyperText Markup Language</dd>

    <dt>CSS</dt>
    <dd>Cascading Style Sheets</dd>
</dl>
## links
Definition: HTML Links are used to connect one webpage to another webpage or website.
- The <a> (anchor) tag is used to create links in HTML.
- The href attribute specifies the URL of the destination page.
- Links are clickable and help users navigate between webpages.
Syntax:
<a href="URL">Link Text</a>
Example
<html>>
<body>
<a href="https://www.google.com">Google</a>
</body>
</html>
Types of Links:
1. External Link – Connects to another website.
2. Internal Link – Connects to another page of the same website.
## Images
HTML Images are used to display pictures on a webpage.
- The <img> tag is used to insert images in HTML.
- The src attribute specifies the image path.
- The alt attribute provides alternative text for an image.
Syntax:
<img src="image.jpg" alt="Picture">
Example:
<html>
<body>
<img src="flower.jpg" alt="Flower" width="200" height="150">
</body>
</html>
Important Points:
1. <img> is an empty tag.
2. It does not require a closing tag.
3. src specifies the image location.
4. width and height control image size.
## 5 Table and forms
# Tables
HTML Tables are used to arrange data in rows and columns on a webpage.

Important Tags:
1. <table> – Defines a table.
2. <tr> – Defines a table row.
3. <th> – Defines a table heading.
4. <td> – Defines table data (cell).
Example:
<html>
<body>
<table border="1">
<tr>
<th>Name</th>
<th>Age</th>
</tr>
<tr>
<td>Rahul</td>
<td>20</td>
</tr>
</table>
</body>
</html>
Output
Name	Age
Rahul	20

Important Points:
- <table> creates a table.
- <tr> creates rows.
- <th> displays bold headings by default.
- <td> displays data in cells.
- Tables help organize information clearly
# forms
Definition: HTML Forms are used to collect user information such as name, email, password and feedback on a webpage.

Important Tags:
1. <form> – Defines an HTML form.
2. <input> – Creates an input field.
3. <label> – Defines a label.
4. <textarea> – Creates a text area.
5. <button> – Creates a button.
6. <select> – Creates a dropdown list.
Example
<html>
<body>
<form>
Name:
<input type="text"><br><br>

Email:
<input type="email"><br><br>

Password:
<input type="password"><br><br>

<input type="submit" value="Submit">
</form>
</body>
</html>
Output:
Name:
Enter your name
Email:
Enter your email
Password:
••••••••
Submit
Important Points:
- Forms collect user data.
- action specifies where form data is sent.
- method specifies how data is sent.
- Forms are commonly used for login, registration and feedback.
## 6 Semantic Html
Semantic HTML uses meaningful HTML tags that clearly describe the purpose of their content to browsers and developers.

Important Semantic Tags:
1. <header> – Defines the header section.
2. <nav> – Defines navigation links.
3. <main> – Defines the main content.
4. <section> – Defines a section of content.
5. <article> – Defines independent content.
6. <aside> – Defines additional content.
7. <footer> – Defines the footer section
<html>
<body>

<header>My Website</header>

<nav>Home | About | Contact</nav>

<main>
<section>
<h2>About Us</h2>
<p>Welcome to my website.</p>
</section>
</main>

<footer>Copyright 2026</footer>

</body>
</html>
## 7 Forms Input Types And Validation
HTML Form Input Types are used to collect different types of user data, while validation checks whether the entered data is correct or not.
1. Common Input Types
1. text – Accepts text.
2. password – Accepts passwords.
3. email – Accepts email addresses.
4. number – Accepts numbers.
5. radio – Allows selecting one option.
6. checkbox – Allows selecting multiple options.
7. date – Selects a date.
8. file – Uploads a file.
9. submit – Submits the form.
10. reset – Resets form data.
2. Example
<form>
Name:
<input type="text"><br><br>

Email:
<input type="email"><br><br>

Age:
<input type="number"><br><br>

Password:
<input type="password"><br><br>

<input type="submit" value="Submit">
</form>
3. HTML Form Validation
Definition: Form Validation is the process of checking user input before submitting a form.

Important Validation Attributes:
1. required – Makes a field compulsory.
2. minlength – Sets minimum characters.
3. maxlength – Sets maximum characters.
4. min – Sets minimum value.
5. max – Sets maximum value.
6. pattern – Defines an input format.
7. type="email" – Checks email format.
4. Validation Example
<form>
<input type="text" required
placeholder="Enter Name">

<input type="email" required
placeholder="Enter Email">

<input type="number" min="1" max="100">

<input type="submit" value="Submit">
</form>
Important Points
- Input types define what kind of data users can enter.
- Validation helps prevent incorrect or incomplete data.
- HTML provides built-in form validation.
- The required attribute makes a field mandatory.
## 8 Accessibility fundamentals
Web Accessibility means designing websites so that everyone, including people with disabilities, can easily use and understand them.
Important Points:
1. Alt Text: Provides descriptions of images using the alt attribute.
2. Semantic HTML: Uses meaningful tags like <header>, <main> and <footer>.
3. Keyboard Navigation: Allows users to navigate websites using a keyboard.
4. Readable Content: Uses clear fonts, text and proper headings.
5. Color Contrast: Uses suitable contrast between text and background.
6. Labels: Uses <label> tags to describe form fields.
Example:
<img src="flower.jpg" alt="Red flower">

<label for="name">Name:</label>
<input type="text" id="name">

<button>Submit</button>
Benefits of Accessibility:
1. Makes websites easy to use for everyone.
2. Helps people with disabilities.
3. Improves user experience.
4. Makes websites more user-friendly.
Note: Web Accessibility helps make websites inclusive and usable by all people.



-
















