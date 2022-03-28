# 1. Description

Basically, learning space platform provides a free learning environment for the users. In other words, this platform encourages users to attend learning spaces which do not have pre-defined rules and specific learning method. It is aimed that each learning space would form a route to best user experience for learning. Learning spaces include question & answer sessions, sharing resources, multiple choice quizzes and meetings. People will be able to search and follow the spaces. Also, the user can follow each other and view the learning spaces of the followed person. The user can earn badges which gives incentive to the users to contribute more due to their activity in the spaces.

# 2. Functional Requirements

## 2.1 Registration

* 2.1.1 Users shall be able to register using e-mail address.
* 2.1.2 Users shall provide a secure password which is longer than 8 characters and includes one uppercase or one special character.
* 2.1.3 Users should confirm their e-mail addresses.
* 2.1.4 Users shall have unique username.
 

## 2.2 User

* 2.2.1 Users shall be able to login in with their e-mails and passwords.
* 2.2.2 Users shall be able to reset their passwords if they forget password or enter wrong passwords for three times.
* 2.2.3 Users shall be able to have and edit their own profile pages.
* 2.2.3 Users shall be able to write brief introduction about themselves. 
* 2.2.4 Users shall earn badges due to their activity.
* 2.2.5 Users shall be able to search learning spaces with keywords.
* 2.2.6 Users shall view the recent activity of other users in profile pages.
* 2.2.7 Users shall be able to ignore the activities of the specific user.
* 2.2.8 Users shall be able to reward other users to contribute feedback mechanism.
* 2.2.9 Users shall display badges next to their usernames.
* 2.2.10 Users shall be able to join any learning space.
* 2.2.11 Users shall be notified about the activities about learning spaces.
* 2.2.12 Users shall be able to create learning spaces.
* 2.2.13 Users shall be able to share invitation link to others.
* 2.2.14 Users shall be able to add profile picture.


## 2.3 Learning Space

* 2.3.1 Learning spaces shall allow both registered and unregistered users to view contents.
* 2.3.2 Learning spaces shall allow users to ask questions.
* 2.3.3 Learning spaces shall allow users to respond questions.
* 2.3.4 Learning spaces shall allow users to share resources.
* 2.3.5 Learning spaces shall allow users to create quizzes.
* 2.3.6 Learning spaces shall allow users to form meetings.
* 2.3.7 Learning spaces shall allow creator user to ignore the activity of specific user in the learning space and prevent displaying.
* 2.3.8 Learning spaces shall be able to display rewards anonymously.

## 2.4 Feedback Mechanism

* 2.4.1 Feedback mechanism shall process the rewards.
* 2.4.2 Feedback mechanism shall assign badges to users due to the rewards and activities.
* 2.4.3 Feedback mechanism shall detect ill-intentioned users and ignore them from learning spaces.
* 2.4.4 Feedback mechanism shall update the badges of users twice in a week. 

# 3. Non-Functional Requirements

## 3.1 Infrastructure
* 3.1.1 [Django](https://www.djangoproject.com) shall be used as framework.
* 3.1.2 By following MVT design pattern, the data of users and learning spaces shall be stored and retrieved by model.
* 3.1.3 By following MVT design pattern, the display of the learning space platform shall be rendered by template.
* 3.1.4 By following MVT design pattern, business logics for feedback mechanism shall be placed in view.
* 3.1.5 By following MVT design pattern, view shall respond HTTP requests.
* 3.1.6 The platform language shall be English.
* 3.1.7 The platform shall support Mozilla and Chrome browsers.

## 3.2 Data Storage
* 3.2.1 Relational database shall be used to store users data.
* 3.2.2 Relational database shall be used to store the data of learning spaces.
* 3.2.3 NoSQL database shall be used to store badges corresponding to the user.

## 3.3 Security & Privacy
* 3.3.1 The platform shall not allow the users to manipulate the data of other users.
* 3.3.2 Users shall agree to Terms of Service and Privacy Policy which complies with [KVKK](https://www.kvkk.gov.tr) and [GDPR](https://gdpr.eu).
