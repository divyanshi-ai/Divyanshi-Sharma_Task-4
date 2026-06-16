# Task 3: CSS Units, Box Models, and Fonts

This project is a webpage that displays a styled image card centered on the screen. It was built strictly using the CSS Box Model and Viewport Units (`vw` and `vh`) to handle the layout and spacing.

## Live Deployment Link
You can view the live, fully responsive deployment of this project by the url submitted .

---

## Project Rules Followed
To meet the assignment requirements, this layout does not use any modern positioning or layout shortcuts:
* No Flexbox (`display: flex`)
* No absolute or relative positioning (`position: absolute` / `position: relative`)
* No scrollbar hiding tricks (`overflow: hidden`)
* No vertical or horizontal scrolling on the page

---

## How the Layout Math Works

The layout divides the screen width and height perfectly using viewport percentages so that everything fits on a single screen without scrolling.

### 1. Width (Left to Right)
* Total Screen Width = 100vw
* Required Left Space = 25vw
* Required Right Space = 25vw
* Remaining Center Card Width = 50vw (100vw - 25vw - 25vw)

### 2. Height (Top to Bottom)
* Total Screen Height = 100vh
* Required Top Space = 10vh
* Required Bottom Space = 10vh
* Remaining Center Card Height = 80vh (100vh - 10vh - 10vh)

Inside the card, the height is shared perfectly between the image (85%) and the button (15%) so they equal 100% of the card's height together.

---

## Project Structure
Both files must be kept in the exact same folder for the stylesheet to link properly:
* `index.html` - Holds the structural HTML markup (image container, image tag, and button).
* `style.css` - Holds the layout spacing, box-sizing reset, and button gradient styles.

---

## How to Run and Test the Project

You can run and test this project using either of the following two methods:

### Method 1: View the Live Deployed Link
1. Click the deployed link submitted.
2. The page will load instantly inside your browser. 
3. To check the fluid box model responsiveness, try resizing your browser window or viewing it on different screen sizes.

### Method 2: Run Locally on Your Computer
1. Download or save both `index.html` and `style.css` into the same folder on your computer.
2. Locate the `index.html` file in your file explorer.
3. Right-click on `index.html` and choose **Open With**, then select any modern web browser (such as Google Chrome, Microsoft Edge, or Mozilla Firefox).
4. Alternatively, you can simply double-click the `index.html` file to open it directly in your default browser.