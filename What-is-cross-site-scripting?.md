# Cross-site scripting (XSS)

Cross-site scripting (XSS) is a form of client-side code injection wherein one can execute malicious scripts into a page. XSS exists whenever input can be interpreted as code. In order to prevent XSS all input should be escaped server-side.

Cross-site scripting can be divided into 4 main categories:

* Reflected XSS
* Stored XSS
* Self-XSS
* DOM based XSS

**Note:** XSS Radar only detects reflected XSS.

## Reflected XSS

Reflected XSS is non-persistent and executes in form of a request.

For example, you may see the following:

~~~
https://example.com/page?url=value
~~~

This vulnerable website does not escape nor validate the input and it is simply placed inside a link:

~~~html
<a href={{ url }}>Link</a>
~~~

Now if one submits the following we are prompted with an alert box display the value `1`:

~~~html
onload=alert(1)
~~~

## Stored XSS

As the name already suggests, stored XSS means that the payload is stored in the page, for example, in form of a comment. This [self-retweeting tweet](https://twitter.com/dergeruhn/status/476764918763749376) used a stored XSS vulnerability to force people loading the page to retweet the tweet. 

The payload looked as follows:

~~~html
<script class="xss">
	$('.xss').parents().eq(1).find('a').eq(1).click();
	$('[data-action=retweet]').click();
	alert('XSS in Tweetdeck')
</script>♥
~~~

If you would like to find out how this payload works, please refer to the fantastic video by Tom Scott.

[![self-retweeting tweet](https://i.ytimg.com/vi/zv0kZKC6GAM/maxresdefault.jpg)](https://www.youtube.com/watch?v=zv0kZKC6GAM)

The [Samy worm](https://samy.pl/popular/tech.html) was also a form of stored XSS in MySpace.

## Self-XSS

Self-XSS requires an attacker to convince (social engineer) the victim into executing the XSS. This form of XSS can neither be sent in form of a URL nor stored in a page.

## DOM based XSS

DOM based XSS is injected client side rather than server side. The name comes from the fact that the DOM is modified and as a result the payload executes.