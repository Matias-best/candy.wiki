#include <iostream>
#include <vector>

using namespace std;

void clearScreen () {
    cout << "\033[H\033[2J";
}
const unsigned KReset   (0);
const unsigned KNoir    (30);
const unsigned KRouge   (31);
const unsigned KVert    (32);
const unsigned KJaune   (33);
const unsigned KBleu    (34);
const unsigned KMAgenta (35);
const unsigned KCyan    (36);

void couleur (const unsigned & coul) {
    cout << "\033[" << coul <<"m";
}
typedef vector <unsigned> line; // un type représentant une ligne de la grille
typedef vector <line> mat; // un type représentant la grille
struct maPosition {
    unsigned abs;
    unsigned ord;
};
unsigned KNbCandies = 5;
void initGrid (mat & grid, const size_t & matSize)
{   // On crée matSize lignes, chacune contenant matSize colonnes
    grid.resize(matSize, line(matSize));

    for (unsigned i = 0; i < matSize; ++i) {
        for (unsigned j = 0; j < matSize; ++j) {
            grid[i][j] = (rand() % KNbCandies) + 1;  // valeurs de 1 à KNbCandies
        }
    }
}
void couleurCandy(unsigned val) {
    switch(val) {
        case 1:
            couleur(KRouge);   break;
        case 2:
            couleur(KVert);    break;
        case 3:
            couleur(KJaune);   break;
        case 4:
            couleur(KBleu);    break;
        case 5:
            couleur(KMAgenta); break;
    }
}
void displayGrid(const mat & grid) {
    clearScreen();

    // remet la couleur du texte par défaut
    cout << "\033[0m";

    size_t N = grid.size();

    for (size_t i = 0; i < N; ++i) {
        for (size_t j = 0; j < N; ++j) {

            unsigned val = grid[i][j];

            if (val >= 1 && val <= KNbCandies) {
                couleurCandy(val);
                cout << val << " ";
            } else {
                couleurCandy(KReset);
                cout << ". ";  // case vide
            }
        }
        cout << endl;
    }
}
void makeAMove(mat & grid, const maPosition & pos, const char & direction) {
    int x = pos.abs;    // ligne
    int y = pos.ord;    // colonne

    // case cible
    int newX = x;
    int newY = y;

    switch(direction) {

    case 'z':  // haut
        newX = x - 1;
        break;

    case 's':  // bas
        newX = x + 1;
        break;

    case 'q':  // gauche
        newY = y - 1;
        break;

    case 'd':  // droite
        newY = y + 1;
        break;
    }

    // Vérification des limites
    if (newX < 0 || newX >= (int)grid.size() || newY < 0 || newY >= (int)grid.size()) {
        cout << "Mouvement impossible (sort de la grille)." << endl;
        return;
    }
    // Permutation (swap)
    std::swap(grid[x][y], grid[newX][newY]);
}

int main()
{    mat grid;
    initGrid(grid, 5);
    displayGrid(grid);
    maPosition p;
    p.abs = 1;
    p.ord = 2;
    makeAMove(grid,p,'z' );
     displayGrid(grid);
    return 0;
}
