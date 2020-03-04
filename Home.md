Voinea Alexandru-Daniel-Gabriel 
Grupa 354 
Documentatie proiect Inteligenta Artificiala 
In acest proiect am avut de identificat limba de provenienta a mai multor texte care erau traduse in engleza din 10 limbi. De asemenea, exista si posibiliatatea ca un text sa provina din limba engleza, astfel ca acesta nu a mai fost tradus. 
1) Retele Neuronala(MLPClassifier)  
a) Pentru inceput am incarcat cele 2983 de fisiere cu exemplele de antrenare si labelurile specifice. 
Am folosit clasificatorul MLP(Multilayer Perceptron), pentru care am ales un numar total de cuvinte de 5500, pentru primele n cuvinte. 
Am folosit modelul bag of words pentru reprezentarea datelor. In acest model,am folosit un dictionar in care sunt sortate descrescator cele mai frecvente 5500 de cuvinte pentru a putea identifica limba de provenienta a textelor traduse in engleza.In urma crearii acestui model am folosit una din normalizarile sugerate de Sergiu la laborator,si anume : "v=(v-np.mean(v))/np.std(v)". 
Am facut un overfitting pe setul de date, astfel ca am ales un numar de modele de antrenare egal cu 2600 si numar de date de validare egal cu 350, iar pentru numarul de date de test au mai ramas 33. 
b)Parametri/Hiperparametri pe care i-am ales pentru MLPClassifier sunt:  
-numarul de perceptroni egal cu 200 pe primul strat si unul singur pe al doilea, am observat in urma testarii pe mai multe numere de straturi ca pe acest caz particular, atunci cand sunt doua straturi acest caz actioneaza cel mai bine. 
-functia de activare pe care am ales-o este "tanh", aceasta returneaza f(x)=tanh(x) 
-solutia aleasa pentru "optimizarea greutatii" este "adam", un optimizator aleator bazat pe gradient propus de catre Kingma, Diederik si Jimmy Ba. Coborarea gradientului aleator mentine o rata de invatare unica (denumita alfa) pentru toate actualizarile, iar rata de invatare nu se modifica in timpul antrenamentului; rata de invatare este adaptata separat pe masusa ce procesul se desfasoara. 
-”penalitatea” aleasa pentru a fi echivalenta cu alpha este egala cu "0.00001", acest parametru ne ajuta sa avem o regularizare cat mai buna a setului nostru de date 
-max_iter=480 este numarul de iteratii ales pana la care sa mearga solutia "adam", pentru acest tip de solutie el determina numarul de epoci(de cate ori fiecare data va fi folosita) 
c)Modul in care am antrenat parametri este prin testare, am luat mai multe seturi de parametri/hiperparametri pentru clasificatorul MLP si mai multe seturi de date pentru numarul de cuvinte care sa fie in dictionar, respectiv pentru numarul de date de antrenare si pentru numarul de date de validare si i-am ales pe cei mai buni. 
d)Durate de antrenare este :  58.63866639137268
e)Pentru acest algoritm pe kaggle pe datele de test publice am obtinut un scor de 0.90480 
  
   
2)LinearSVC(este similar cu SVC-ul care are ca parametrul kernel=’linear’, insa se muleaza mai bine pe seturile de date mai mari) 
a) Pentru inceput am incarcat cele 2983 de fisiere cu exemplele de antrenare si labelurile specifice. 
Am folosit clasificatorul LinearSVC, pentru care am ales un numar total de cuvinte de 7000, pentru primele n cuvinte. 
Am folosit modelul bag of words pentru reprezentarea datelor. In acest model,am folosit un dictionar in care sunt sortate descrescator cele mai frecvente 7000 de cuvinte pentru a putea identifica limba de provenienta a textelor traduse in engleza. 
Am facut un overfitting pe setul de date, astfel ca am ales un numar de modele de antrenare egal cu 2600 si numar de date de validare egal cu 350, iar pentru numarul de date de test au mai ramas 33. 
b) Parametri/Hiperparametri pe care i-am ales pentru LinearSVC sunt: 
-”penalty”,norma folosita este egala  “l2”, care este default 
-hiperparametrul C(termenul de eroare al lui “penalty”) este egal cu “0.01” 
-max_iter este egal cu 4000, am ales aceasta valoare, deoarece in urma rularii numarul de iteratii care era pus default era depasit. 
c) Modul in care am antrenat parametri este prin testare, am luat mai multe seturi de parametri/hiperparametri pentru clasificatorul LinearSVC si mai multe seturi de date pentru numarul de cuvinte care sa fie in dictionar, respectiv pentru numarul de date de antrenare si pentru numarul de date de validare si i-am ales pe cei mai buni. 
d)Durata de antrenare este : 50.4445698261261
e)Pentru acest algoritm pe kaggle pe datele de test publice am obtinut un scor de 0.85953 
  
  