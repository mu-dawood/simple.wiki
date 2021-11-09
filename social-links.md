# Social media
## you can check is any string matches social link
> like this 
```dart
   var url="http://fb.com/xxx";
   print(url.isFacebookUrl())
```

> you can also get the parsed data
```dart
   var url="http://fb.com/xxx";
   var facebookUrl=url.facebookUrl;
   print(facebookUrl.name); //prints xxx
```

# here are the full list

* Parse string to angle company url
```dart 
.   AngelCompanyUrl? get angelCompany; 
```

* Parse string to angle job url

```dart 
.   AngelJobUrl? get angelJob; 
```

* check string is angel comapny valid url
```dart 
.   bool isAngelCompany(); 
```

* check string is angel job valid url
```dart 
.   bool isAngelJob(); 
```

* Parse string to crunchbase organization url
```dart 
.   CrunchbaseOrganizationUrl? get crunchbaseOrganization; 
```

* Parse string to crunchbase person url
```dart 
.   CrunchbasePersonUrl? get crunchbasePersonUrl; 
```

* check string is runchbase organization url
```dart 
.   bool isCrunchbaseOrganization(); 
```

* check string is crunchbase person url
```dart 
.   bool isCrunchbasePerson(); 
```

* Parse string to facebook url
```dart 
.   FacebookUrl? get facebookUrl; 
```

* Check string is facebook url
```dart 
.   bool isFacebookUrl(); 
```

* Parse string to github url
```dart 
.   GitHubUrl? get gitHubUrl; 
```

* Check string is github url
```dart 
.   bool isGitHubUrl(); 
```

* Parse string to google plus url

```dart 
.   GooglePlusUrl? get googlePlusUrl; 
```

* Check string is google plus url
```dart 
.   bool isGooglePlusUrl(); 
```

* Parse string to hacker news url

```dart 
.   HackerNewsUrl? get hackerNewsUrl; 
```

* Check string is hacker news user url
```dart 
.   bool isHackerNewsUserUrl(); 
```

* Check string is hacker news url
```dart 
.   bool isHackerNewsItemUrl(); 
```

* Parse string to instagram  url

```dart 
.   InstagramUrl? get instagramUrl; 
```

* Check string is instagram url
```dart 
.   bool isInstagramUrl(); 
```

* Parse string to linkedin  url

```dart 
.   LinkedInUrl? get linkedInUrl; 
```

* Check string is linkedin profile url
```dart 
.   bool isLinkedInProfile(); 
```

* Check string is linkedin companey url
```dart 
.   bool isLinkedInCompaney(); 
```

* Check string is linkedin post url
```dart 
.   bool isLinkedInPost(); 
```

* Parse string to reddit  url
```dart 
.   RedditUrl? get redditUrl; 
```

* Check string is reddit url
```dart 
.   bool isRedditUrl(); 
```

* Parse string to snapchat  url
```dart 
.   SnapchatUrl? get snapchatUrl; 
```

* Check string is snapchat url
```dart 
.   bool isSnapchatUrl(); 
```

* Parse string to stack exchange  url
```dart 
.   StackexchangeUrl? get stackexchangeUrl; 
```

* Check string is stack exchange url
```dart 
.   bool isStackexchangeUrl(); 
```

* Parse string to stackoverflow question  url
```dart 
.   StackoverflowQuestionUrl? get stackoverflowQuestionUrl; 
```

* Check string is stackoverflow question url
```dart 
.   bool isStackoverflowQuestionUrl(); 
```

* Parse string to stackoverflow user  url
```dart 
.   StackoverflowUserUrl? get stackoverflowUserUrl; 
```

* Check string is stackoverflow user url
```dart 
.   bool isStackoverflowUserUrl(); 
```

* Parse string to telegram profile  url
```dart 
.   TelegramProfileUrl? get telegramProfileUrl; 
```

* Check string is telegram profile  url
```dart 
.   bool isTelegramProfileUrl(); 
```

* Parse string to medium post url
```dart 
.   MediumPostUrl? get mediumPostUrl; 
```

* Check string is  medium post url
```dart 
.   bool isMediumPostUrl(); 
```

* Parse string to medium user url
```dart 
.   MediumUserUrl? get mediumUserUrl; 
```

* Check string is  medium user url
```dart 
.   bool isMediumUserUrl(); 
```

* Parse string to twitter status url
```dart 
.   TwitterStatusUrl? get twitterStatusUrl; 
```

* Check string is twitter status  url
```dart 
.   bool isTwitterStatusUrl(); 
```

* Parse string to twitter user url
```dart 
.   TwitterUserUrl? get twitterUserUrl; 
```

* Check string is twitter user  url
```dart 
.   bool isTwitterUserUrl(); 
```

* Parse string to youtube channel url
```dart 
.   YoutubeChannelUrl? get youtubeChannelUrl; 
```

* Check string is youtube channelr  url
```dart 
.   bool isYoutubeChannelUrl(); 
```

* Parse string to youtube video url
```dart 
.   YoutubeVideoUrl? get youtubeVideoUrl; 
```

* Check string is youtube video  url
```dart 
.   bool isYoutubeVideoUrl(); 
```

* Parse string to youtube user url
```dart 
.   YoutubeUserUrl? get youtubeUserUrl; 
```

* Check string is youtube user  url
```dart 
.   bool isYoutubeUserUrl(); 
```