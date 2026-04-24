var referralPeriod = 30;
var url = window.location.href;
var cjEvent;
var isCjCookiePresent = false;
var debug = false;
  
if (url.includes('cjevent')) {
    var start = url.indexOf('cjevent');
    var end = url.length;
    var query = url.substring(start, end);
    var newEnd = query.indexOf('&');
    if (newEnd == -1) {
        newEnd = query.length
    };
    cjEvent = query.substring(8, newEnd);
    if(debug) console.log('found cjevent in URL: ' + cjEvent);
    checkForCjCookie();
} 
else {
    checkForCjCookie();
};

function getCjCookieValue() {
    var name = "cjevent=";
    var decodedCookie = decodeURIComponent(document.cookie);
    var ca = decodedCookie.split(';');
    for (var i = 0; i < ca.length; i++) {
        var c = ca[i];
        while (c.charAt(0) == ' ') {
            c = c.substring(1);
        }
        if (c.indexOf(name) == 0) {
            var value = (c.substring(name.length));
            if (value != undefined) {
                if(debug) console.log('Found CJ Cookie');
                isCjCookiePresent = true;
                return value;
            }
        }
    }
}

function checkForCjCookie() {
  
    var name = "cjevent=";
    var decodedCookie = decodeURIComponent(document.cookie);
    var ca = decodedCookie.split(';');
    for (var i = 0; i < ca.length; i++) {
        var c = ca[i];
        while (c.charAt(0) == ' ') {
            c = c.substring(1);
        }
        if (c.indexOf(name) == 0) {
            var value = (c.substring(name.length));
            if (cjEvent != undefined) {
                if(debug) console.log('Found CJ Cookie');
                isCjCookiePresent = true;
                updateCookie();
            } else if (value != undefined) {
              if(debug) console.log('Found CJ Cookie, even though nothing in URL, Cookie: ' + value);
                setCjCookie('cjevent', value, referralPeriod);
            } else {
                if(debug) console.log(i);
            }
        }
    }
    if (cjEvent && !isCjCookiePresent) {
        if(debug) console.log('cjevent in URL but no cookie');
        setCjCookie('cjevent', cjEvent, referralPeriod);
    }
}

function updateCookie() {
    if (isCjCookiePresent) {
        if(debug) console.log('Deleting cookie');
        setCjCookie('cjevent', "", -1);
        if(debug) console.log('Adding new cookie');
        setCjCookie('cjevent', cjEvent, referralPeriod);
    }
}

function setCjCookie(cname, cvalue, exdays) {
    var d = new Date();
    d.setTime(d.getTime() + (exdays * 24 * 60 * 60 * 1000));
    var expires = "expires=" + d.toUTCString();
    document.cookie = cname + "=" + cvalue + ";" + expires + ";path=/";
    
    // this can only work if the cart has an item in it
  	storeId(cvalue);    
}


function storeId(value) {
    if(debug) console.log("storing event ID: " + cjEvent);
    $.ajax({
        type: "POST",
        url: '/cart/update.js',
        data: {
            "attributes[cjevent]": value
        },
        success: function(d) {
            if(debug) console.log("success " + d);
        },
        dataType: 'json'
    });
};
