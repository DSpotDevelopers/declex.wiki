# **DecleX Introduction** #

DecleX is a library that aims to get closer to the idea of a fully Declarative Language for Android Development. It is totally based on <a href="https://github.com/excilys/androidannotations/wiki" target="_blank">AndroidAnnotations</a>, as it, we want to facilitate the writing and the maintenance of Android applications, to the highest level which has not been achieved up to now.

But that's not all, in the last years, we programmers have struggled with new APIs, and most of them get obsolete in a very short period of time so all we have to do is keep learning those APIs once again and again, plus the fact that they are not easy to understand and frequently we make mistakes by only copying from a previous implementation, spending hours in what should be something as easy as a declaration... and that's what DecleX helps to do... reducing lines of codes to just declaring what we want.

But instead of words, let's see this in an example... Most of us have implemented before APIs like Facebook Login for Android, or Google+ Platform for Android... It depends on programmers, but how many lines do we have to write again and again just for implementing those APIs in our applications? With Declex we do it in few lines of code... or better, declarations of what we want to do:

```java
@UseFacebookSDK
@UseEventBus
@EActivity(R.layout.activity_login)
public class LoginActivity extends Activity {

    @Action
    S2<FacebookSDKLoginEvent, MainActivity> btnFacebookLogin;

}
```

But what does exactly this code do?... well, in an activity exists a Button with id "btnFacebookLogin", when we click on it, we request to Facebook SDK to Login the user, and after a successful login, we open a new Activity called MainActivity. 

DecleX stands over 4 Pillars: [**Models**](Models), **Events**, **Views Population and Data Recollection**, and **Actions**. 

We’ve used many Open Source Libraries, first of all [AndroidAnnotations](https://github.com/excilys/androidannotations), [ActiveAndroid](https://github.com/pardom/ActiveAndroid), [EventBus](https://github.com/greenrobot/EventBus), [Picasso](http://square.github.io/picasso/), [GSon](https://github.com/google/gson). For sure you have used some of those libraries before and definitely they helped us to save a lot of time, besides that they help us to make the code cleaner and easier to maintain. So proudly we have included them into our library, helping us to achieve our goals.

>Important! This documentation should be read in conjuction to <a href="https://github.com/excilys/androidannotations/wiki" target="_blank">AndroidAnnotations documentation</a>, because it is an important part of DecleX library as well.
