# TP7-R303

Exo1

Exo1

@startuml

ControleurDAcces *-- Alarme
ControleurDAcces *-- Porte
ControleurDAcces *-- Archive
ControleurDAcces *-- BaseDeDonnees
ControleurDAcces *-- Voyant
ControleurDAcces *-- Minuterie
ControleurDAcces *-- Clavier
Archive *-- Tentative


class ControleurDAcces {
CodeSaisi
}
class Voyant {
Couleur:String
Allume:boolean
}
class BaseDeDonnees{
CodeIndividuel:Int
}
class Minuterie{
DureeSaisie:TIME
}
class Clavier{

}
class Alarme{

}
class Porte{

}
class Archive{

}
class Tentative{

}


@enduml





Suite TP (diagramme de séquences)



@startuml
actor Utilisateur
Utilisateur -> Clavier :Saisie chiffre 1
Clavier -> Controleur :envoi chiffre 1
Controleur -> voyR :allume
Controleur -> voyV :allumer
Controleur -> Minuterie :démarrer(5s)
activate Minuterie
Utilisateur -> Clavier :Saisie chiffre 2
Clavier -> Controleur :envoi chiffre 2
Utilisateur -> Clavier :Saisie chiffre 3
Clavier -> Controleur :envoi chiffre 3
Utilisateur -> Clavier :Saisie chiffre 4
Clavier -> Controleur :envoi chiffre 4
Controleur o-> Minuterie :arrêter
Minuterie --> Controleur :fin Minuterie
deactivate Minuterie
Controleur o-> voyR :éteindre
Controleur -> BD :vérifier code
BD o--> Controleur :OK
Controleur o-> Porte :dévérouiller
Controleur o-> Minuterie :démarrer(20s)
activate Minuterie
Utilisateur -> Porte :Ouvrir/entrer/fermer
Minuterie <- Controleur :arrêter
Minuterie --> Controleur :OK
deactivate Minuterie
Controleur o-> Archive :archiver
Controleur o-> voyV :éteindre


@enduml

