

 <!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta name="container"content="web design, affordable web design, professional web design">
  	<meta name="author" content="Brad Traversy">
  		  <meta name="keywords" content="web design, affordable web design, professional web design">
  		  <link rel="canonical" href="/" />
        <link rel="icon" type="image/png" sizes="16x16" href="informatique.png">
    <title>fast MIA ¹ (uac)</title
   <link rel="stylesheet" href="style.css"/>
      </head>
 <body >
<Style>
 { font: 13px/1.5 Arial, Helvetica,sans-serif;
  padding:0;
  margin:0;
  background-color:#35424a;
}

/* Global */
.container{
  width:80%;
  margin: auto;
  overflow:hidden;
}

ul{
  margin:0;
  padding:0;#4077ff
}

/* Header **/
header{
  background:#35424a;
  color:#ffffff;
  padding-top:30px;
  min-height:70px;
  border-bottom:#e8491d 3px solid;
}

header a{
  color:burlywood;
  text-decoration:none;
  text-transform: uppercase;
  font-size:16px;
}

header li{
  float:left;
  display:inline;
  padding: 0 20px 0 20px;
}

header #branding{
  float:left;
}

header #branding h1{
  margin:0;
}

header nav{
  float:right;
  margin-top:10px;
}

header .highlight, header .current a{
  color:#e8491d;
  font-weight:bold;
}

header a:hover{
  color:#cccc00;
  font-weight:bold;
}


#informatique{
  min-height:100px;
  background:url('informatique.jpg') no-repeat;
  background-position: center;
  background-size: cover;
  text-align:center;
  color:#ffffff;
}

#informatique h1{
  margin-top:100px;
  font-size:48px;
  margin-bottom:10px;
}

#informatique p{
  font-size:20px;
}
aside#sidebar .quote input, aside#sidebar .quote textarea{
  width:90%;
  padding:5px;
}

article#main-col{
  float:left;
  width:65%;
}


ul#LES ÉVÉNEMENTS DU JOUR li{
  list-style: none;
  padding:17px;
  border: #cccccc solid 1px;
  margin-bottom:5px;
  background:#e6e6e6;
}

footer{
  padding:20px;
  margin-top:10px;
  color:#ffffff;
  background-color:#35424a;
  text-align: center;
}

/* Media Queries */
@media(max-width: 768px){
  header #branding,
  header nav,
  header nav li,
  #newsletter h1,
  #newsletter form,
  #boxes .box,
  article#main-col,
  aside#sidebar{
    float:none;
    text-align:center;
    width:100%;
  }

  header{
    padding-bottom:20px;
  }

  #informatique h1{
    margin-top:40px;
  }
</Style>
<header>
    <div class="container">
        <div id="branding">
<h1>BLOC <span class="highlight">MIA¹-UAC</span></h1>
</div>
<nav>
          <ul>
            <li class="current"><a href="inde.html">✓ ACCUEIL</a></li>
            <li><a href="<  MIA¹PROG.html"> ✓ PROGRAMMES DE COURS ET EMPLOIS DU TEMPS  </a></li>
            <li><a href="COURS EXOS".html">LES COURS ET EXERCICES MIA </a></li>
            <li><a href="LES ÉVÈNEMENTS">✓ LES ÉVÉNEMENTS DU JOUR </a></li>
          </ul>
        </nav>
      </div>
    </header>

<section id="informatique">
      <div class="container">
        <h1>BIENVENUE SUR  LE BLOC DES MATHÉMATIQUES</h1>
<p style="background-color: burlywood;"> Cette page est mise a la disposition de tous les étudiants de la MIA (L¹,L²,L³) du département des mathématiques .Elle  contient tous les programmes,tous les cours et exercices,des informations très capitales ainsi que tous les évènements (a venir ou déjà passé) de la MIA </p>
        </div>
        </section>  
        <section id="photo" >
        <div class="container"
        <footer>
            <p>MIA (uac), copyright & copy;2023</p>
        </footer> </div>
        </section>
</body>
</html>
