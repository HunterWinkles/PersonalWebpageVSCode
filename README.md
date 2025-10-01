# PersonalWebpageVSCode
/* Center content and limit width */
.container {
    max-width: 800px; /* keeps text readable */
    margin: 0 auto; /* centers the container */
    padding: 20px;
    background-color: #ffffff; /* white background inside container */
    box-shadow: 0 4px 8px rgba(0,0,0,0.1); /* subtle shadow */
    border-radius: 8px; /* rounded corners */
}
<body>
  <div class="container">
    <h1>Hunter Winkles</h1>
    <h2>Major: Cloud DevOps</h2>
    ...
  </div>
</body>
h1 {
    background: linear-gradient(to right, #1a73e8, #42a5f5);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
}

h2 {
    color: #1a73e8;
}
ul {
    list-style-type: square; /* makes bullets squares */
    padding-left: 20px;
}

li {
    margin-bottom: 0.7em;
}
a {
    color: #1a73e8;
    text-decoration: none;
    transition: color 0.3s ease;
}

a:hover {
    color: #0b47a1; /* slightly darker on hover */
    text-decoration: underline;
}
body {
    font-family: 'Arial', sans-serif;
}

h1, h2 {
    font-family: 'Georgia', serif;
}
