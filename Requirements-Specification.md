# 1. Description

Basically, learning space platform provides a free learning environment for the users. In other words, this platform encourages users to attend learning spaces which do not have pre-defined rules and specific learning method. It is aimed that each learning space would form a route to best user experience for learning. Learning spaces include question & answer sessions, sharing resources, multiple choice quizzes and meetings. People will be able to search and follow the spaces. Also, the user can follow each other and view the learning spaces of the followed person. The user can earn badges which gives incentive to the users to contribute more due to their activity in the spaces.

# 2. Functional Requirements

## 2.1 Registration

* 2.1.1 Users shall be able to register using e-mail address.
* 2.1.2 Users shall provide a secure password which is longer than 8 characters and includes one uppercase or one special character.
* 2.1.3 Users should confirm their e-mail addresses.
* 2.1.4 Users shall have unique username.
* 2.1.5 

## 2.2 User

* 2.2.1 Users shall be able to login in with their e-mails and passwords.
* 2.2.2 Users shall reset their passwords if they forget password or enter wrong passwords for three times.
* 2.2.3 Users shall have and edit their own profile pages.
* 2.2.3 Users shall write brief introduction about themselves. 
* 2.2.4 Users shall earn badges due to their activity.

## 2.3 Learning Space


## 2.4 Feedback Mechanism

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
