# Ex.06 Book Front Cover Page Design
## Date:

## AIM:
To design a book front cover page using HTML and CSS.

## DESIGN STEPS:

### Step 1:
Create a Django Admin project.

### Step 2:
Create an app in the Django interface.

### Step 3:
Create a folder named 'static' in the app folder.

### Step 4:
Create a new HTML file in the static folder.

### Step 5:
Write the HTML code with relevant CSS properties.

### Step 6:
Choose the appropriate style and color scheme.

### Step 7:
Insert the images in their appropriate places.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM:
```
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>The Art of Becoming</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    background: #171027;
    font-family: Georgia, serif;
    padding: 20px;
}

.cover {
    width: 420px;
    min-height: 720px;
    padding: 30px 20px;
    text-align: center;
    color: #ffe3df;

    background:
        radial-gradient(circle at 85% 90%,
        #f6a3b5, transparent 35%),
        linear-gradient(145deg,
        #17102f, #594078, #bd789d);

    border: 5px solid #d9a7b9;
    box-shadow: 0 0 30px black;
}

.top {
    font-size: 16px;
    letter-spacing: 8px;
    margin-bottom: 30px;
}

h1 {
    font-size: 53px;
    font-style: italic;
    line-height: 1.15;
    margin: 10px 0;
    color: #ffe1dc;
}

.decor {
    font-size: 25px;
    margin: 12px;
}

.tagline {
    font-size: 16px;
    font-style: italic;
    line-height: 1.6;
    margin: 20px 0;
}

.photo-frame {
    width: 175px;
    height: 235px;
    margin: 30px auto;
    border: 5px solid #f4c8d5;
    border-radius: 100px 100px 12px 12px;
    overflow: hidden;
    background: #fff1e9;
    box-shadow: 0 0 15px #f4c8d5;
}

.photo-frame img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
}

.author {
    margin-top: 25px;
    font-size: 27px;
    letter-spacing: 6px;
    color: #ffe5df;
}

.bottom {
    font-size: 23px;
    margin-top: 15px;
}

@media(max-width: 450px) {
    .cover {
        width: 100%;
    }

    h1 {
        font-size: 43px;
    }
}
</style>
</head>

<body>

<div class="cover">

    <div class="top">
        ✦ A NOVEL ✦
    </div>

    <h1>
        The Art of<br>
        Becoming
    </h1>

    <div class="decor">
        🦋 ✨ 🦋
    </div>

    <div class="tagline">
        Every chapter is a new beginning,<br>
        every page is a new possibility.
    </div>

    <!-- YOUR PHOTO -->

    <div class="photo-frame">
        <img src="myphoto.jpeg" alt="Deepthi's Photo">
    </div>

    <div class="decor">
        ✧ ♡ ✧
    </div>

    <div class="author">
        DEEPTHI K
    </div>

    <div class="bottom">
        ───── ♡ ─────
    </div>

</div>

</body>
</html>

```

## OUTPUT:
![alt text](<Screenshot (140).png>)


## RESULT:
The program for designing book front cover page using HTML and CSS is completed successfully.
