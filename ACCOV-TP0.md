1.a.    2 threads en meme temps- ( thr1 et thr2 )
1.b.   Chaque processus incremente jusqu'a 100 000 au maximum d'ou il fallait arriver jusqu'a 200 000; mais puisqu'il y a un parallelisme (2 threads) on n'arrive pas a 200 000
1.c.   On a de valeur initiale fixe 1 et la valeur finale est variable mais ne depasse pas la valeur 200 001 (au max), mais a cause au parallelisme ca n'arrivera jamais.
1.d.   Valeur 109643  , Valeur 153984 , Valeur 192802,  Valeur 192655,  Valeur 193213 .... d'ou il y a un probleme de synchronisation.

2. a.   Le difference entre thr1.run() et thr1.start() est que start cree une nouvelle Thread (create a new Thread) tandis que run ne cree aucune thread mais seulement execute le thread courant normalement.
2. b.    2 processus.
2. c.    cpt
2. d.    100 000 par chaque processus car il n'y a pas de parallelisme.
2. e.    VALEUR 200001
2. f.    Apres plusieurs execution a on toujours la mm valeur d'ou le processus 1 s'execute et puis commence l'execution du processus 2; d'ou run then start.

3. Programme Coureur Egoiste

public class P2 extends Thread {
   private static int tick = 0; 
   private String _name;
    	public P2(String name) { 
_name = name; } 
    public void run() {
while (tick < 40000000) {
tick++; // tick est un entier initialisé à 0 
// tick représente le nombre de millisecondes écoulées depuis 
// le début de l'exécution du CoureurEgoiste 
if ((tick % 5000) == 0) {
System.out.println("Thread #" + Thread.currentThread().getName()+
" tick = " + tick); 
System.out.println (_name);
 	} 
} }

 public static void main(String args[]) {
P2 T1 = new P2("processus1");
P2 T2 = new P2("processus2");
P2 T3 = new P2("processus3");
T1.start();
T2.start();
T3.start();
}
}  

4.   ?????



5.  

 public class P2c extends Thread {
   
    private static int tick = 0; 
   private String _name;
    	public P2(String name) { 
_name = name; } 
    public void run() {
while (tick < 40000000) {
tick++; // tick est un entier initialisé à 0 
// tick représente le nombre de millisecondes écoulées depuis 
// le début de l'exécution du CoureurEgoiste 
if ((tick % 5000) == 0) {
System.out.println("Thread #" + Thread.currentThread().getName()+
" tick = " + tick); 
System.out.println (_name);
 	} 
} 
System.out.println("fin de P2c"); System.exit(0); }

public static void main(String args[]) {
P2 T1 = new P2("processus1");
P2 T2 = new P2("processus2");
P2 T3 = new P2("processus3");
T1.start();
T2.start();
T3.start();
}

}


6. 

 public class P2c2 extends Thread {
   
    private static int tick = 0; 
   private String _name;
    	public P2(String name) { 
_name = name; } 
    public void run() {
while (tick < 40000000) {
tick++; // tick est un entier initialisé à 0 
// tick représente le nombre de millisecondes écoulées depuis 
// le début de l'exécution du CoureurEgoiste 
if ((tick % 5000) == 0) {
System.out.println("Thread #" + Thread.currentThread().getName()+
" tick = " + tick); 
System.out.println (_name);
 	} 
} }

 public static void main(String args[]) {
P2 T1 = new P2("processus1");
Thread.currentThread().setPriority (T1.MAX_PRIORITY);
P2 T2 = new P2("processus2");
Thread.currentThread().setPriority (T2.MIN_PRIORITY);
P2 T3 = new P2("processus3");
T1.start();
T2.start();
T3.start();

}
} 

7.    

fin du main
le train TGV part
le train CORAIL part
le train TGV roule
le train TGV s'arrête
le train CORAIL roule
le train CORAIL s'arrête
BUILD SUCCESSFUL (total time: 21 seconds)


fin du main
le train CORAIL part
le train TGV part
le train TGV roule
le train CORAIL roule
le train TGV s'arrête
le train CORAIL s'arrête

2 Processus qui s'execute en parallelisme mais avec des valeurs initiales differentes TGV 10 et Corail 20;  et celui qui demarre le premier doit attendre (sleep) 500 milliseconds avant qu'il imprime qu'il roule alors que le second attend 1000 milliseconds d'ou il y a un parallelisme ainsi que pour l'arret aussi un sleep de 500 milliseconds alors que l'autre attend 1000 milliseconds puis l'impression de l'arret.


8.


