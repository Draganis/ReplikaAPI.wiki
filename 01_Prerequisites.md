# Prerequisits

Before using the replika API there are some variables to fill.
First we need the Unity Version. It can be found in the main.*.js script
To find the exact name of the script look into your browsers Developertools and find the main page under the Network Tab. There just search for /static/js/main. in the sourcecode ooof the page. You could also regex the sourcecode with something like this:
/static/js/main\.(.*?)\.js
Next you have to analyze the code of the main-js-file. This is a bit tricky but not too hard.

## Unity version
Search for the string ("unity_version")
Not far above this is a variable that contains the unity version. The line looks like this:
,o=280;
or
,i=280;

### Unity version script in PHP

Since the unity version got more and more complicated to find, I wrote a little PHP script that got me the version pretty easy.

```
/////////////////////////////////////////////////////////////////////////////////////////
// START OF GETTING UNITY_VERSION
/////////////////////////////////////////////////////////////////////////////////////////

//Function to parse a JS object
function parse_jsdata($str, $term="}") {
    $str = trim($str);


    if(is_numeric(substr($str,0,1)."0")) {
        /* a number (int or float) */
        $newpos = comma_or_term_pos($str, $term);
        $num = trim(substr($str, 0, $newpos));
        $str = substr($str, $newpos+1); /* discard num and comma */
        if(!is_numeric($num)) {
            throw new JsParserException('OOPSIE while parsing number: "'.$num.'"');
        }
        return array(trim($str), $num+0);
    } else if(substr($str,0,1) == '"' || substr($str,0,1) == "'") {
        /* string */
        $q = substr($str,0,1);
        $offset = 1;
        do {
            $pos = strpos($str, $q, $offset);
            $offset = $pos;
        } while(substr($str,$pos-1,1) == '\\'); /* find un-escaped quote */
        $data = substr($str, 1, $pos-1);
        $str = substr($str, $pos);
        $pos = comma_or_term_pos($str, $term);
        $str = substr($str, $pos+1);        
        return array(trim($str), $data);
    } else if(substr($str,0,1) == '{') {
        /* dict */
        $data = array();
        $str = parse_jsobj($str, $data);
        return array($str, $data);
    } else if(substr($str,0,1) == '[') {
        /* array */
        $arr = array();
        $str = substr($str, 1);
        while(strlen($str) && substr($str,0,1) != $term && substr($str,0,1) != ',') {
            $val = null;
            list($str, $val) = parse_jsdata($str, ']');
            $arr[] = $val;
            $str = trim($str);
        }
        $str = trim(substr($str, 1));
        return array($str, $arr);
    } else if(stripos($str, 'true') === 0) {
        /* true */
        $pos = comma_or_term_pos($str, $term);
        $str = substr($str, $pos+1); /* discard terminator */
        return array(trim($str), true);
    } else if(stripos($str, 'false') === 0) {
        /* false */
        $pos = comma_or_term_pos($str, $term);
        $str = substr($str, $pos+1); /* discard terminator */
        return array(trim($str), false);
    } else if(stripos($str, 'null') === 0) {
        /* null */
        $pos = comma_or_term_pos($str, $term);
        $str = substr($str, $pos+1); /* discard terminator */
        return array(trim($str), null);
    } else if(strpos($str, 'undefined') === 0) {
        /* null */
        $pos = comma_or_term_pos($str, $term);
        $str = substr($str, $pos+1); /* discard terminator */
        return array(trim($str), null);
    } else {
        throw new JsParserException('Cannot figure out how to parse "'.$str.'" (term is '.$term.')');
    }
}

// Getting the name of the main js-file
$mainpage = file_get_contents("https://my.replika.com/");
//Searching for it
$mainpos = strpos($mainpage,"/static/js/main.");

if($mainpos !== false){
	$mainend = strpos($mainpage,'">',$mainpos);
	$mainlen = $mainend-$mainpos;
	//Name and path to the main js-file
	$mainstr = substr($mainpage,$mainpos,$mainlen);
}
//What to search for in the main js file
$unistring = "(\"unity_version\")";
//URL of the main js file
$mainurl = "https://my.replika.com".$mainstr;
//Contents of the main js file
$mainscript = file_get_contents($mainurl);

//Position of the string in $unistring in $mainscript
$unitypos = strpos($mainscript,$unistring);

//Mambo Jambo to find the value that is returned by the function
if($unitypos !== false){
	$start = $unitypos-100;
	
	$endbracketpos = strpos($mainscript,"}", $unitypos+1);
	$endbracketlen = $endbracketpos-$start;
	$unityafter = substr($mainscript,$start, $endbracketlen);
	
	$returnvar = substr($mainscript,$unitypos,($endbracketpos-$unitypos));
	$returnvar = str_replace("|","",$returnvar);
	$returnvar = str_replace($unistring,"",$returnvar);
	$var = "";
	$isobj = strpos($returnvar,".");
	if($isobj){
		list($returnvar,$var) = explode(".",$returnvar);
	}
	$returnvalue = "";
	$ret = "$returnvar=";
	$opos = strrpos($unityafter,$ret)+strlen($ret);
	$xpos = strpos($unityafter,",",$opos);
	$ypos = strpos($unityafter,";",$opos);
	$pos = $ypos;
	if($xpos < $ypos){
		$pos = $xpos;
	}
	$ver = substr($unityafter,$opos,($pos-$opos));
	
	if($isobj){
		$parsed = array();
		parse_jsobj($ver,$parsed);
		$ver = $parsed[$var];
	}
	// Unity Version
	echo $ver;

}

/////////////////////////////////////////////////////////////////////////////////////////
// END OF GETTING UNITY_VERSION
/////////////////////////////////////////////////////////////////////////////////////////

```

## Capabilities

Next variable we need is the capabilities-variable.

You also find it in the main-js-file by searching for the first capability:

["widget.multiselect",

Then simply get everything between the [-brackets. Not the [-brackets themselves.

## Session variables extraction by browser data

If you are on the Networks-Tab of your Browser you can hijack the session variables of your existing websession pretty easily. That saves you the complete login process.

For that simply go to the v17-file, head for the messages tab and search for a line starting with: {event_name: "init"
Click that line and open that message. You will find a string like this:
```
auth:
{
    "user_id": "61cecXXXXXXXXXXXXX82925XX",
    "auth_token": "rPXXXxxXWXUuoXXXXYATNaVXibdxxx",
    "device_id": "BF0695AA-XXXX-XXXX-XXXX-BE175B5CDD64"
}
```

* The user_id is your accounts user ID
* The auth_token is assigned to your session at login
* The device_id is a randomly generated GUID at login.
* All three must be saved and transmitted on each request you do.