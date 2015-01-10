Diese Repository beinhaltet das Ergebnis des Hackathlons, der Vorlesung Objekttechnologien, im Wintersemester 14/15, von Gruppe XY.
Ziel unseres Projekts war es, das Spiel "TicTacToe" mehrspielerfähig und mithilfe eines REST-Webservices zu implementieren. Zusätzlich sollte ein GUI-Client erstellt werden, welcher mit dem Server kompatibel ist.
Im Spiel selbst werden vier verschiedene Zustände unterschieden:
1) Der Spieler ist nicht mit dem Server verbunden
2) Der Spieler ist mit dem Server verbunden und wartet in der "Lobby" auf Gegenspieler
3) Der Spieler befindet sich im Spiel und ist am Zug
4) Der Spieler befindet sich im Spiel und ist nicht am Zug

Realisiert wurde der Server mit einem embedded Jetty-Server. Der Client arbeitet in der Basis mit der Referenzimplementierung von JAX-RS - Jersey. Die GUI wurde mithilfe des Eclipse-Plugins "WindowBuilder" erstellt.

Folgend ein paar Screenshots vom Ergebnis:

![](http://fs1.directupload.net/images/150110/qicwhh36.png)

![](http://fs2.directupload.net/images/150110/mrulvvu9.png)

![](http://fs2.directupload.net/images/150110/2gym74cg.png)