##1. AnswerController    
###1.1 GetAnswers    
-vraća sve odgovore    
-putanja: localhost/api/Answer    
-tip metode: GET    
-vraća XML    
###1.2 GetAnswer    
-vraća odgovor    
-putanja: localhost/api/Answer/{id}    
-parametar: id    
-tip metode: GET    
-vraća XML    
###1.3 PutAnswer    
-ažurira odgovore    
-putanja: localhost/api/Answer/{id, answer}    
-parametar: id, odgovor(answer)    
-tip metode: PUT    
-tip odgovora: XML    
###1.4 PostAnswer    
-kreira odgovor    
-putanja: localhost/api/Answer/{id, answer}    
-parametar: odgovor(answer)    
-tip metode: POST    
-tipo odgovora: XML    
###1.5 DeleteAnswer    
-briše odgovor    
-putanja:localhost/api/Answer/{id}    
-parametar: id    
-tip metode: DELETE    
-tip odgovora: XML    

##2. GroupController    
###2.1 GetGroups    
-vraća sve grupe    
-putanja: localhost/api/Group    
-tip metode: GET    
-vraća XML    
###2.2 GetGroup    
-vraća grupu    
-putanja: localhost/api/Group/{id}    
-parametar: id    
-tip metode: GET    
-vraća XML    
###2.3 PutGroup    
-ažurira grupe    
-putanja: localhost/api/Group/{id, group}    
-parametar: id, grupa(group)    
-tip metode: PUT    
-tip odgovora: XML    
###2.4 PostGroup    
-kreira grupu    
-putanja: localhost/api/Group/{group}    
-parametar: grupa(group)    
-tip metode: POST    
-tipo odgovora: XML    
###2.5 DeleteGroup    
-briše grupu    
-putanja: localhost/api/Group/{id}    
-parametar: id grupe    
-tip metode: DELETE    
-tip odgovora: XML    

##3. QuestionController    
###3.1 GetQuestions    
-vraća sva pitanja    
-putanja: localhost/api/Question    
-tip metode: GET    
-vraća XML    
###3.2 GetQuestion    
-vraća pitanje    
-putanja: localhost/api/Question/{id}    
-parametar: id    
-tip metode: GET    
-vraća XML    
###3.3 PutQuestion    
-ažurira pitanja    
-putanja: localhost/api/Question/{id, question}    
-parametar: id, pitanje(question)    
-tip metode: PUT    
-tip odgovora: XML    
###3.4 PostQuestion    
-kreira pitanje    
-putanja: localhost/api/Question/{question}    
-parametar: pitanje(question)    
-tip metode: POST    
-tip odgovora: XML    
###3.5 DeleteQuestion    
-briše opitanje    
-putanja: localhost/api/Question/{id}    
-parametar: id    
-tip metode: DELETE    
-tip odgovora: XML    

##4. TestController    
###4.1 GetTests    
-vraća sve testove    
-putanja: localhost/api/Tests    
-tip metode: GET    
-vraća XML    
###4.2 GetTest    
-vraća test    
-putanja: localhost/api/Test/{id}    
-parametar: id    
-tip metode: GET    
-vraća XML    
###4.3 PutTest    
-ažurira testove    
-putanja: localhost/api/Test/{id, test}    
-parametar: id, test    
-tip metode: PUT    
-tip odgovora: XML    
###4.4 PostTest    
-kreira test    
-putanja: localhost/api/Test/{test}    
-parametar: test    
-tip metode: POST    
-tipo odgovora: XML    
###4.5 DeleteTest    
-briše test    
-putanja: localhost/api/Test/{id}    
-parametar: id    
-tip metode: DELETE    
-tip odgovora: XML    
