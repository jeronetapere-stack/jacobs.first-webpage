<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>jacobs web</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    
    <nav>
        <ul>
            <li><a href="index.html">JACOB</a></li>
             <li><a href="index.html">DOGE</a></li>
              <li><a href="index.html">TIKTOK</a></li>
               
                
        </ul>
    </nav>
    <div class="flex-container">
     <img height="400px" width="500px" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS_CbH12ZcFYrQpjPLSoLzMEsAleEkn9-czTQ&s">
     <div class="text-container">
<h1>hey there people</h1>
<p>hi im jacob and im a new coder and im trying to code more things like games,websites, and this is acctualy my first website and i hope you like it</p>
   <a href="https://www.tiktok.com/@donglekong" class="cta-button"> tiktok</a>
   
     </div>
    </div>
    

    my css code 

    @import url('https://fonts.googleapis.com/css2?family=Roboto:ital,wght@0,100..900;1,100..900&display=swap');
 
:root{
    --base-color:#ffffff;
    --text-color: #000000;
    --primary-color: #ffc06e;
    --secondary-color: #8d8dff;
    --color-1: #f3f6f9;
    --color-2: #f3f7f9;
    --color-3: #f6f3f9;
}

*{
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

*{
    margin:0;
    padding:0;
    box-sizing: border-box;
}

html{
    font-family: roboto;
    color:var(--text-color);
}
 
body{
   padding:1em
   background-color(--base-color);
}

h1, h2, h3{
    font-family: roboto;
}

nav{
    margin:1em auto 3em auto;
    width:min(1000px,100%)
}
 nav ul{
    display: flex;
    align-items: center;
    list-style-type: none;
    gap:2em
 }

nav li:first-child{
    margin-right: auto;
    font-family: roboto;
    font-weight: bold;
}

nav a{
    text-decoration: none;
    color: var(--text-color);
}

nav a:hover{
    text-decoration: underline;
}


header,section{
 margin:2em auto;
 width:min(75, 100%);
 background-color: var(--color-1);
 padding:min (2em, 15%);
 border-radius:1em;
}
.flex-container{
    display:flex;
    justify-content: center;
    align-items: center;
    flex-wrap: wrap;
    gap:3em;
}
header img{
    max-width: 100%;
    border-radius: 1em;
    object-fit: cover;
    object-position: bottom;
}


.text-container{
    flex:0 1 34em;
}


h1{
    font-size: 2.5em;
}

secondary{
    background-color: var(--secondary-color);
}

section{
    padding: 3em min(2em, 15%);
    background-color: var(--color-2);
    text-align: center;
}

h2{
    font-size: 2em;
}

section p{
    margin-top: 1em;
    font-size: 1.25rem;
}
.cta-button{
    display: inline-block;
    text-decoration: none;
    color: white;
    background-color: var(--primary-color);
    padding: .75em 1.25rem;
    border-radius: 5em;
    font-weight: 600;
}


</body>
</html>
