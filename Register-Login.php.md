`<?php`

`include 'config.php';`
`session_start();  `


`echo "test0";  `
`if(isset($_POST["username"]) && isset($_POST["password"]))  `
`{  `
    `echo "test if";`
    `if(1==2)  `
    `{   `
    `$message = "<span class='alertmessage'>$message</span>";`
                          
    `}  `
    `else  `
    `{  `
        `echo "test1";`
        `$count = DB::getVar("SELECT COUNT(*) FROM users WHERE username = ? AND password = ?",array($_POST["username"],$_POST["password"]));`
        `echo "$count";`
        `echo "test2";`
        `if($count > 0)  `
        `{  `
            `echo "test3";`
            `$_SESSION["username"] = $_POST["username"];`
            `echo "test4";  `
               `#http://localhost:8888/e-ticaret/metronic_v4.7.5/theme/e-ticaret/`
            `try  `
            `{  `
                `#header('Location: localhost:8888/e-ticaret/metronic_v4.7.5/theme/e-ticaret/index.php');`
                `echo "<script type='text/javascript'>window.top.location='http://localhost:8888/e-ticaret/metronic_v4.7.5/theme/e-ticaret/index.php';</script>";`
                `echo "test5";`
            `} catch(Exception $error)  `
            `{  `
              `echo $error->getMessage();  `
          `} `
          `echo "test5"; `
      `}    `
      `else  `
      `{  `
         `$message = '<label>Wrong Data</label>';  `
     `}  `
 `}  `
`}  `

`$remail = $_POST["remail"];`
`$rusername = $_POST["rusername"];`
`$rpassword = $_POST["rpassword"];`
`$rrpassword = $_POST["rrpassword"];`
`$rmessage =''; `
`echo "rtest1";`

`$uppercase = preg_match('@[A-Z]@', $rpassword);`
`$lowercase = preg_match('@[a-z]@', $rpassword);`
`$number    = preg_match('@[0-9]@', $rpassword);`

`if(!$uppercase || !$lowercase || !$number || strlen($password) < 8) {`
  `// tell the user something went wrong`
`}`



`if((empty($_POST["remail"]) || empty($_POST["rusername"]) || empty($_POST["rpassword"]) ||  !empty($_POST["rrpasword"])) ||   `
    `($rpassword != $rrpassword) || !filter_var($remail, FILTER_VALIDATE_EMAIL) || !$uppercase || !$lowercase || !$number || strlen($rpassword) < 8  )`
`{`
    `echo "rtest2";`
    `$rmessage ='Please Complete the All Fields and Check the Password';`

`}`
`else`
`{`
    `echo "rtest3";`
    `$id = DB::insert('INSERT INTO users (username, email, password) VALUES (?, ?, ?)',array($rusername, $remail, $rpassword));`
    
    `echo "rtest5";`

`}`



`?>`