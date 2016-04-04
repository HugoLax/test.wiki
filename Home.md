#include <stdio.h>
#include <string.h>
#include <time.h>
#include <stdlib.h>
typedef enum {enumFichier, enumDossier} typeInfo;

struct Fichier {
	char nom[50];
	typeInfo type;
	int taille;
	time_t date;

	int capacite_max ; // capacite max du dossier
	int quantite_enfant; // quantite d'enfant dans le dossier
	struct Fichier *parent;
	struct Fichier *enfant[];
};

typedef struct Fichier Fichier;



	void creerElement(char nom[], int taille, Fichier *fichier, typeInfo enumType){
		/* Date */
		time_t mytime;
		mytime = time(NULL);

		/* Fichier Racine */
		Fichier *element = malloc (sizeof(Fichier));
		element->parent = malloc (sizeof(Fichier));
		element->parent = fichier ;
		element->taille = taille;
		strcpy(element->nom, nom);
		element->type = enumType ;
		element->date = mytime;
		fichier->enfant[fichier->quantite_enfant] = malloc(sizeof(Fichier));
		fichier->enfant[fichier->quantite_enfant] = element ;



		/*if(fichier->quantite_enfant == fichier->capacite_max) {

			}
		*/
		fichier->quantite_enfant++;

	}

	void cd (Fichier *fichier, char path[]){

		int i =0;

		printf("Avant le for\n");
		for(i = 0; i < fichier->quantite_enfant; i++) {
			printf("apres le for\n");
				if(strcmp(fichier->enfant[i]->nom, path) == 0 && fichier->enfant[i]->type == enumDossier) {
					printf("dans le if\n");
					fichier = fichier->enfant[i] ;
				}
		}
	}

	void crf(char nom[], int taille, Fichier *fichier){
		creerElement(nom, taille, fichier, enumFichier);
	}

	void mkdir(char nom[], int taille, Fichier *fichier){
		creerElement(nom, taille, fichier, enumDossier);
	}



int main( ) {

		/* Racine */
		Fichier *element_actuel = malloc (sizeof(Fichier));
		element_actuel->taille = 0 ;
		element_actuel->capacite_max = 2 ;

		//Fichier *temp = malloc (sizeof(Fichier));
		//element_actuel->capacite_max = 6 ;

		/* Fichier 1 */
		Fichier *element = malloc (sizeof(Fichier));
		element->parent = malloc (sizeof(Fichier));
		element->taille = 3;
		element->capacite_max = 2 ;
		//element->enfant = NULL ;


		//printf("%d", element->capacite_max);

		crf("TEST", 10, element);
		crf("TEST2", 35, element);

		mkdir("TESTDossier", 10, element);
		mkdir("TEST2Dossier", 35, element);


		cd(element, "TESTDossier");

		//memcpy(element , cd(element, "TESTDossier"), sizeof(element));

		//element = element_actuel ;

		printf("%d", element->enfant[0]->type);
		printf("%d \n", element->enfant[1]->type);

		printf("Quantite enfant %d \n", element->quantite_enfant);
		printf("%d \n", element->enfant[3]->type);

		printf("nom de element %s ", element_actuel->nom);

 /*
 time_t mytime;
 mytime = time(NULL);
 printf(ctime(&mytime));
 */

 //Book2.date = mytime;
 //printf("%s",ctime(&Book2.date));
















   return 0;
}
