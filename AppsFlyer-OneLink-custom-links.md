# Setting deferred deep linking: 
### Open OneLink page to add new deferred deep linking:
Step 1: Open OneLink page
![Screen Shot 2020-12-13 at 10 11 05 PM](https://user-images.githubusercontent.com/70741884/102015830-71dfa800-3d90-11eb-834d-5611d43ae470.png)
Step 2: Select app (Dev or Staging or Production):

Note:
Dev app name:【DEV】キレイライン矯正

Staging app name:【STG】キレイライン矯正

Production app name: キレイライン公式アプリ

![Screen Shot 2020-12-13 at 10 16 30 PM](https://user-images.githubusercontent.com/70741884/102015944-f8948500-3d90-11eb-8fcb-b7a05d5e9b31.png)
Step 3: Click add custom link to add new deferred deep link:
![Screen Shot 2020-12-13 at 10 18 33 PM](https://user-images.githubusercontent.com/70741884/102015991-3e514d80-3d91-11eb-89a5-b801ff98bfd3.png)
Image below is page to add new deferred deep link.
![Screen Shot 2020-12-14 at 7 24 40 AM](https://user-images.githubusercontent.com/70741884/102036615-e26ce000-3df5-11eb-8a6b-a71d7d7768a8.png)

### Add new deferred deep linking:
Step 1: Enter name of deferred deep link (Not show with user):

Note: This name used for management purposes only
![Screen Shot 2020-12-14 at 7 27 27 AM](https://user-images.githubusercontent.com/70741884/102036629-e698fd80-3df5-11eb-91d2-bf5593a7e886.png)

Step 2: Select Attribution tab and owned media source:

AppsFlyer will use owned media source to recording and measure... 
![Screen Shot 2020-12-14 at 10 23 02 AM](https://user-images.githubusercontent.com/70741884/102037078-e64d3200-3df6-11eb-89af-0892cb7d4e44.png)

Step 3: Select tab Deep Linking & redirections

Scroll to group with title: Set what happens when existing app users, who have the app installed, click the link

This group we will setup deeplink when:
New user click link -> go to AppStore -> install app -> open app -> perform this deeplink

User have app installed -> click the link ->  perform this deeplink

![Screen Shot 2020-12-14 at 10 39 56 AM](https://user-images.githubusercontent.com/70741884/102038148-14cc0c80-3df9-11eb-83f4-2f66c1e2e355.png)

Step 4: Enter a Deep Link:

Documents about Deep Link of app: https://docs.google.com/spreadsheets/d/1to8_I-p-sPC1aPC6y4MdcGB_bSre7i7YM0MYWvuNplw/edit#gid=411905346 

Example: We want user go to list notification

{url-scheme}://list_message

Note: {url-scheme}

In dev app: replace {url-scheme} with smile

In staging app: replace {url-scheme} with kirelignstg

In production app(App in AppStore): replace {url-scheme} with kireilign

Example setup for Dev app: {url-scheme}://list_message -> smile://list_message
![Screen Shot 2020-12-14 at 11 08 41 AM](https://user-images.githubusercontent.com/70741884/102039560-ccaee900-3dfc-11eb-9206-7d15e1058e2d.png)

Example setup for Production app: {url-scheme}://list_message -> kireilign://list_message
![Screen Shot 2020-12-14 at 11 11 02 AM](https://user-images.githubusercontent.com/70741884/102039699-316a4380-3dfd-11eb-8df5-c9f0b294dda9.png)

Step 5: Generate Link:

Click generate Link in bottom

Click Long URL and copy it(Importance: you must copy Long URL not short URL)

![Screen Shot 2020-12-14 at 11 14 06 AM](https://user-images.githubusercontent.com/70741884/102039915-cb31f080-3dfd-11eb-9b8b-d3e2d8a4b48a.png)