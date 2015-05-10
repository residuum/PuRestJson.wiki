This tutorial will show you, how you can create your own Twitter client for Pd. You will learn how to use PuREST JSON for OAuth authentication, and you will be able to apply the methodology to create clients for other webservices.

In the examples folder, you can find the patch `twitter-client.pd`. You will only need to fill in your credentials, that you will get with the patch itself.

In this tutorial, I will use the following notation:
* `[my object]`: an object with the name "my-object".
* `[my own message(`: a message with the content "my own message".

## Basic Explanation of OAuth
With OAuth, a user can give an application (here: Puredata) access to a webservice (here: Twitter) without giving the application your login to the service.

To do so, the application needs its own token and secret (client credentials, consumer key and consumer secret), as well as the user's (token credentials, access token and access token secret). The token credentials are different to the login name and password for the service.

As the token credentials are different from login name and password, the webservice and / or user can restrict the application, so that it may only perform certain actions, but not all (e.g. only read access, not showing sensitive informations).

When the application has both tokens and secrets, it needs to sign each request to the service with these.
Most of these is done under the hood of `[oauth]`. What you will learn in this tutorial, is how to get your application token and secret, the user's token and secret, and how to read developer documentation. The latter skill is important for creating your own clients for other services.

**Caveat!** This document makes some assumptions, which were true at the time of the last edit (May 2015): My client credentials are still valid, despite me giving it away in the example patch. Twitter have not changed their API, or the API is still supported.

This document goes through the file `twitter-client.pd` in the examples step by step.

## Setting Up Your Application
All information about the Twitter API can be found at [https://dev.twitter.com/](https://dev.twitter.com/).

For this tutorial, we will use PuREST JSON as a registered application. This application has both read and write access. If you want to reliably use Pd as a Twitter client, and / or want to restrict your client to read access only, you will need to register your client.

### Registering Your Client
Login at [https://dev.twitter.com/](https://dev.twitter.com/) with your Twitter login. Click on the <em>create your application</em> and create your application. Leave the field <em>Callback URL</em> empty.

After registering your application, you get your consumer key and secret. These are needed for any communication with twitter.

On that page, you can also create your own access token and access token secret.

### Getting Access Token and Access Token Secret
This section discusses the operations in the subpatch `[pd authorize]`.

![pd authorize](https://raw.github.com/residuum/PuRestJson/master/manual/twitter-authorize.png)

You may skip this step, if you created your own access token and access token secret at the Twitter website.

Initialize `[oauth]` with the base URL, consumer key, and consumer secret (the instance of `[oauth]` already uses the PuREST JSON credentials). 

Use `[POST /oauth/request_token(` method at `[oauth]`. `[oauth]` will issue a request to https://api.twitter.com/oauth/request_token and sign the request with the consumer credentials.

In your Pd console, you will hopefully get something similar to this:

    data1: symbol oauth_token=(YOUR_TEMP_TOKEN)&amp;oauth_token_secret=(YOUR_TEMP_TOKEN_SECRET)&amp;oauth_callback_confirmed=true
    status1: list oauth bang

Now we have an temporary access token / secret pair. With this pair, we need to tell our user (YOU!) to go to Twitter and get a PIN to generate the real access token / secret pair.

Open a web browser and go to https://api.twitter.com/oauth/authorize?oauth_token=(YOUR_TEMP_TOKEN)&amp;oauth_token_secret=(YOUR_TEMP_TOKEN_SECRET)&amp;oauth_callback_confirmed=true. This will get you to a website, where you can authorize PuREST JSON for using the Twitter API. After authorization, you will see YOUR_PIN in large friendly letters printed on a web page. We will need these for the next step.

Now you get a PIN. This PIN will enable you to create your access token and access token key.

First, we have to tell `[oauth]` to use your new oauth access token and credentials. To do so, we will need to use the temporary access token / secret pair for signing the next OAuth request. We can do this either by editing the creation values of `[oauth]` or by sending a `[init BASE_URL CONSUMER_KEY CONSUMER_SECRET YOUR_TEMP_TOKEN YOUR_TEMP_TOKEN_SECRET(` to it. Use your return values from before.
Now send the PIN to Twitter to finally generate the read access token / secret pair. Use `[POST access_token oauth_identifier=YOUR_PIN(` for `[oauth]` to do so.

Hopefully, you get a message similar to this in your Pd console:

    data1: symbol oauth_token=(YOUR_ACCESS_TOKEN)&amp;oauth_token_secret=(YOUR_ACCESS_TOKEN_SECRET)&amp;user_id=(YOUR_USER_ID)&amp;screen_name=(YOUR_TWITTER_SCREEN_NAME)

### Test Your Twitter Client
This section describes the subpatch `[pd simple-operations]`.

![pd simple-operations](https://raw.github.com/residuum/PuRestJson/master/manual/twitter-simple.png)

You will need to tell `[oauth]` to use a) consumer key / secret pair and b) access token / secret pair. To do so, either set these (with the base url for all requests) in the creation arguments, or send these to it with the `[init(` message. Do this with the right instance of `[oauth]`.

Now, get your home timeline by issuing `[GET /1.1/statuses/home_timeline.json(` to `[oauth]`. Does your timeline appear in the Pd console? Great!

Now you can even send tweets from inside Pd. To do so, POST your status update. Two things must be considered: The message must be correctly URL encoded using `[urlparams]`. This example only sets the text, for more parameters, [see the documentation](https://dev.twitter.com/rest/reference/post/statuses/update).

## Let's Search and Sonify Tweets
This section discusses the subpatch `[pd sonify-it]` and includes operations on JSON data.

![pd sonify-it](https://raw.github.com/residuum/PuRestJson/master/manual/twitter-sonify.png)

As this example is quite complicated, this is seperated in diverse subpatches. 

### Search for Data
The [search API is extensively documented](https://dev.twitter.com/rest/public/search). In our case we search for tweets containing the hashtag `#Puredata`. This leads to an output similar to the following on the end of `[oauth]`.

    \{"statuses":[\{"metadata":\{"iso_language_code":"en"\\,"result_type":"recent"\}\\,"created_at":"Thu Apr 09 21:33:41 +0000 1970"\\,"id":111\\,"id_str":"111"\\,"text":"#PureData 

The next logical step is disecting the message and finding suitable data for sonification. This example settles on the tweet message, user name and display name.

### Transform the JSON string to Pd symbols
This section discusses the subpatch `[pd data-transform]`.

![Transforming the JSON data](https://raw.github.com/residuum/PuRestJson/master/manual/twitter-json.png)

We first feed the output of `[oauth]` to the first instance of `[json-decode]`. This will generate a sequence of lists on the left output. After removing the list keyword using `[list trim]`, we can select only the symbol following the `statuses` beginning. This contains the status data.

Using the second `[json-decode]` we decode the statuses. This is a JSON array, so we get a sequence of several objects that are decoded. We strip off the list keyword, and route our status members `text` and `user`. `user` is a JSON object itself, so we need another instance of `[json-decode]` to get `name` and `screen_name` from the object. As the output may contain spaces, instances of `[list2symbol]` or `[l2s]` from zexy are used to generate correct symbols.

We pack these objects while not using the first inlet of `[pack]` for data. This gets connected to the right outlet of the second `[json-decode]`, so that after each array of the `statuses` array something like the following list is sent to the left outlet of the subpatch:

    0 #Puredata\ is\ Turing\ complete!\ Yay Joe\ Doe joedoe1

Beware: `\` is the escape character in Pd, so that the space following it is not a separator between two atoms but part of the symbol. This translates to: The user `Joe Doe` with the Twitter handle `joedoe1` has tweeted `#Puredata is Turing complete! Yay`.

After everything is analysed, the first `[json-decode]` is done and outputs a bang on its right outlet, which is connected to the right outlet of the subpatch.

Directly after the subpatch, `[fifop]` from zexy is used to store all lists of atoms. Using the bang from the right outlet of the subpatch, we can retrieve the first list and process it, beginning with `[unpack]`ing the list. Notice, that the first outlet is discarded, as this contains always `0`.

### Sonifying the Data
This is just a rough sketch of what else is going on in the patch.

The tweet text is subsequently split into a sequence of the ASCII codes of the characters using `[spell]` from cyclone. Another FIFO buffer is used to store this sequence and is triggered by a metro. As the first ASCII codes 0x00 - 0x32 are non-printable characters, we do not generate a sound for those. The rest of the ASCII codes are interpreted as MIDI notes.

For the name, we find the length of the symbol by using `[symbol2list]` or `[s2l]` from zexy with an empty separator. Counting the length of the resulting list with `[list length]`, we get the symbol length. The length of the name is used to determine the volume of the tweet sonification.

Lastly we take the length of the username and use it to modify the frequency of an LFO.

## What's up with the Base URL stuff? Why Is It Used as the First Parameter to Everything?
Consumer key and secret as well as access token and secret are sensitive data. Anybody getting the consumer key / secret pair in their hands can pose as that application to the webservice. Likewise, anybody getting their hand on the access token / secret pair **can use the webservice with the provided accessibilty**.
That means, if you send your OAuth request to the wrong webservice provider, you will get a 404 error back - in the best of all cases.

In the worst case, the wrong webservice provider is malicious and guesses, that you wanted to use Twitter and use your credentials to **pose as your application with your access credentials**.

Now, if you set base URL to http://example.com and issue a `[GET http://example.org/test(`, `[oauth]` will perform a GET request to http://example.comhttp://example.org/test, something not existant.

## What Else Can I Do Now? Or: How to Read the API Documentation
This section assumes, that you are not a professional programmer or do not have much experience in reading API reference documents.

Now, that we have a functional Twitter client, what are the possibilities? And how can I get information on how to use OAuth with other webservices?

Well, first go to [the documentation from Twitter](https://dev.twitter.com/docs) themselves. All you need to know is there.

OK, just joking. As this library is called PuREST JSON and `[oauth]` is used for OAuth signed RESTful requests, we need to read the [REST API documention](https://dev.twitter.com/docs/api/1.1) "only".

### How Do I Know the Right Steps to Get My Login Information?
Take the documentation for any method, e.g. [GET statuses/mentions_timeline](https://dev.twitter.com/docs/api/1.1/get/statuses/mentions_timeline).

On the right side, you see a section "Resource Information", which contains "Authentication: Requires user context" as a link.

So, we click on that link, and go to a page that tells us about OAuth authentication. We will need to use OAuth, so there is the link "Using OAuth" that gets us to another overview page. We will need to get an access token, which leads us to [this wonderful selection page](https://dev.twitter.com/docs/auth/obtaining-access-tokens).

What do we want to do? We have a (kind of) desktop app, that can't access a browser, so we will need to use ... [PIN-based authorization](https://dev.twitter.com/docs/auth/pin-based-authorization). And now, all the steps are linked from there.

### How Do I Read A Documentation Entry?
OK, now that we have found our method to call, we need to know how to do our call.

Let's say, you want to tweet from Pd and have already found the method [POST statuses/update](https://dev.twitter.com/docs/api/1.1/post/statuses/update).

![Screenshot from Twitter website](https://raw.github.com/residuum/PuRestJson/master/manual/twitter-documentation.png)

The important parts are marked with yellow by me. On the bottom of the page you can see examples, that tell you how to use the method.

That's all there is, there's no inherent magic.
