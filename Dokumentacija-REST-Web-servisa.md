##1. AnswerController    
###1.1 GetAnswers    
-vraća sve odgovore    
-putanja: localhost/api/Answer    
-tip metode: GET    
-vraća JSON       
###1.2 GetAnswer    
-vraća odgovor    
-putanja: localhost/api/Answer/{id}    
-parametar: id    
-tip metode: GET    
-vraća JSON    
###1.3 PutAnswer    
-ažurira odgovore    
-putanja: localhost/api/Answer/{id, answer}    
-parametar: id, odgovor(answer)    
-tip metode: PUT    
-tip odgovora: JSON    
###1.4 PostAnswer    
-kreira odgovor    
-putanja: localhost/api/Answer/{id, answer}    
-parametar: odgovor(answer)    
-tip metode: POST    
-tipo odgovora: JSON    
###1.5 DeleteAnswer    
-briše odgovor    
-putanja:localhost/api/Answer/{id}    
-parametar: id    
-tip metode: DELETE    
-tip odgovora: JSON    

##2. GroupController    
###2.1 GetGroups    
-vraća sve grupe    
-putanja: localhost/api/Group    
-tip metode: GET    
-vraća JSON    
###2.2 GetGroup    
-vraća grupu    
-putanja: localhost/api/Group/{id}    
-parametar: id    
-tip metode: GET    
-vraća JSON    
###2.3 PutGroup    
-ažurira grupe    
-putanja: localhost/api/Group/{id, group}    
-parametar: id, grupa(group)    
-tip metode: PUT    
-tip odgovora: JSON    
###2.4 PostGroup    
-kreira grupu    
-putanja: localhost/api/Group/{group}    
-parametar: grupa(group)    
-tip metode: POST    
-tipo odgovora: JSON    
###2.5 DeleteGroup    
-briše grupu    
-putanja: localhost/api/Group/{id}    
-parametar: id grupe    
-tip metode: DELETE    
-tip odgovora: JSON    

##3. QuestionController    
###3.1 GetQuestions    
-vraća sva pitanja    
-putanja: localhost/api/Question    
-tip metode: GET    
-vraća JSON    
###3.2 GetQuestion    
-vraća pitanje    
-putanja: localhost/api/Question/{id}    
-parametar: id    
-tip metode: GET    
-vraća JSON    
###3.3 PutQuestion    
-ažurira pitanja    
-putanja: localhost/api/Question/{id, question}    
-parametar: id, pitanje(question)    
-tip metode: PUT    
-tip odgovora: JSON    
###3.4 PostQuestion    
-kreira pitanje    
-putanja: localhost/api/Question/{question}    
-parametar: pitanje(question)    
-tip metode: POST    
-tip odgovora: JSON    
###3.5 DeleteQuestion    
-briše pitanje    
-putanja: localhost/api/Question/{id}    
-parametar: id    
-tip metode: DELETE    
-tip odgovora: JSON    

##4. TestController    
###4.1 GetTests    
-vraća sve testove    
-putanja: localhost/api/Tests    
-tip metode: GET    
-vraća JSON    
###4.2 GetTest    
-vraća test    
-putanja: localhost/api/Test/{id}    
-parametar: id    
-tip metode: GET    
-vraća JSON    
###4.3 PutTest    
-ažurira testove    
-putanja: localhost/api/Test/{id, test}    
-parametar: id, test    
-tip metode: PUT    
-tip odgovora: JSON    
###4.4 PostTest    
-kreira test    
-putanja: localhost/api/Test/{test}    
-parametar: test    
-tip metode: POST    
-tipo odgovora: JSON    
###4.5 DeleteTest    
-briše test    
-putanja: localhost/api/Test/{id}    
-parametar: id    
-tip metode: DELETE    
-tip odgovora: JSON    

##5. CourseController    
###5.1 GetCours    
-vraća sve kurseve    
-putanja: localhost/api/Course    
-tip metode: GET    
-vraća JSON    
###5.2 GetCours    
-vraća kurs    
-putanja: localhost/api/Course/{id}    
-parametar: id    
-tip metode: GET    
-vraća JSON    
###5.3 PutCours    
-ažurira kurseve    
-putanja: localhost/api/Course/{id, cours}    
-parametar: id, kurs(Course cours)    
-tip metode: PUT    
-tip odgovora: JSON    
###5.4 PostCours    
-kreira kurs    
-putanja: localhost/api/Course/{cours}    
-parametar: kurs(Course cours)    
-tip metode: POST    
-tip odgovora: JSON    
###5.5 DeleteCours    
-briše kurs    
-putanja: localhost/api/Course/{id}    
-parametar: id kursa    
-tip metode: DELETE    
-tip odgovora: JSON    
   
##6. FinishedTestController    
###6.1 GetFinishedTests    
-vraća sve gotove testove    
-putanja: localhost/api/FinishedTests    
-tip metode: GET    
-vraća JSON     
###6.2 GetFinishedTest    
-vraća gotov test    
-putanja: localhost/api/FinishedTests/{id}    
-parametar: id    
-tip metode: GET    
-vraća JSON    
###6.3 PutFinishedTest    
-ažurira gotov test    
-putanja: localhost/api/FinishedTests/{id, finishedtest}    
-parametar: id, gotov test(FinishedTests finishedtest)    
-tip metode: PUT    
-tip odgovora: JSON    
###6.4 PostFinishedTest    
-kreira gotov test    
-putanja: localhost/api/FinishedTests/{finishedtest}    
-parametar: gotov test(FinishedTests finishedtest)    
-tip metode: POST    
-tip odgovora: JSON    
###6.5 DeleteFinishedTest    
-briše gotov test    
-putanja: localhost/api/FinishedTests/{id}    
-parametar: id    
-tip metode: DELETE    
-tip odgovora: JSON    

##7. NotificationController     
###7.1 GetNotifications    
-vraća sve notifikacije    
-putanja: localhost/api/Notification    
-tip metode: GET    
-vraća JSON    
###7.2 GetNotification    
-vraća notifikaciju    
-putanja: localhost/api/Notification/{id}    
-parametar: id    
-tip metode: GET    
-vraća JSON    
###7.3 PutNotification    
-ažurira notifikacije    
-putanja: localhost/api/Notification/{id, notification}    
-parametar: id, notifikacija(Notification notification)    
-tip metode: PUT    
-tip odgovora: JSON    
###7.4 PostNotification    
-kreira notifikaciju    
-putanja: localhost/api/Notification/{notification}    
-parametar: notifikacija(Notification notification)    
-tip metode: POST    
-tip odgovora: JSON    
###7.5 DeleteNotification    
-briše notifikaciju    
-putanja: localhost/api/Notification/{id}    
-parametar: id    
-tip metode: DELETE    
-tip odgovora: JSON    