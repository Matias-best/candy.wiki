#include <iostream>
#include <vector>
#include <iomanip>
using namespace std;

const unsigned KReset   (0);
const unsigned KNoir    (30);
const unsigned KRouge   (31);
const unsigned KVert    (32);
const unsigned KJaune   (33);
const unsigned KBleu    (34);
const unsigned KMAgenta (35);
const unsigned KCyan    (36);

unsigned KNbCandies =4;

typedef vector <unsigned> line; // un type représentant une ligne de la grille
typedef vector <line> mat; // un type représentant la grille
typedef pair <unsigned, unsigned> position; // une position dans la girlle

void couleur (const unsigned & coul)
{
    cout << "\033[" << coul <<"m";
}
void clearScreen ()
{
    cout << "\033[H\033[2J";
}
void initGrid (mat & grid, const size_t & size)
{
    grid.resize(size,line(size,1));

    for(unsigned i=0;i<grid.size();i=i+1)
    {
        for(unsigned j=0;j<grid.size();j=j+1)
        {
            grid[i][j]= rand() % KNbCandies + 1;
        }
    }
}
void couleurCandy(unsigned bonbon)
{
    switch(bonbon)
    {
        case 1:
            couleur(KRouge);
            break;
        case 2:
            couleur(KVert);
            break;
        case 3:
            couleur(KJaune);
            break;
        case 4:
            couleur(KBleu);
            break;
    }
}
void  displayGrid (const mat & grid)
{
    clearScreen();
    for(unsigned i=0;i<grid.size();i=i+1)
    {
        for(unsigned j=0;j<grid.size();j=j+1)
        {   unsigned bonbon = grid[i][j];
            if (bonbon >= 1 && bonbon <= KNbCandies)
            {
                couleurCandy(bonbon);
                cout << setw(3) << bonbon << " ";
            } else
            {
                couleurCandy(KReset);
                cout << setw(3) << 0 << " "; // case vide
            }
        }
        cout << endl;
    }

}
struct maPosition
{
    int abs;
    int ord;
};

void makeAMove(mat & grid, const maPosition & pos,  char & direction)
{
    int x = pos.abs; // ligne
    int y = pos.ord; // colonne
    // case cible
    cout << "choisi une ligne: ";
    cin >> x;
    cout << "choisir une colonne: ";
    cin >> y;
    cout <<"où veut tu te deplacer : z(haut), q(gauche), d(droite), s(bas)";
    cin >> direction;
    int newX = x;
    int newY = y;

    switch(direction)
    {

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
    if (newX < 0 || newX >= (int)grid.size() || newY < 0 || newY >= (int)grid.size())
    {
        cout << "newX = " << newX << " newY = " << newY << " grid.size() : " << (int)grid.size() << endl;
        cout << "Mouvement impossible (sort de la grille)." << endl;
        return;
    }
    // Permutation (swap)
    swap(grid[x][y], grid[newX][newY]);

}
bool atLeastThreeInAColumn (const mat & grid, maPosition & pos, unsigned & howMany)
{
    // Parcours colonne par colonne
    for (int col = pos.ord; col < grid.size(); col=col+1)
    {
        unsigned count = 1;                 // Compte du nombre de valeurs identiques consécutives
        for (unsigned lig = 1; lig < grid.size(); lig=lig+1)
        {
            if (grid[lig][col] == grid[lig-1][col])
            {
                count++;
            }
            else
            {
                if (count == 3)
                {
                    pos.abs = lig - count;  // ligne de départ
                    pos.ord = col;          // colonne
                    howMany = count;
                    cout << "\nSuite detectée !" << endl;
                    cout << "Début en ligne : " << pos.abs
                         << ", colonne : " << pos.ord << endl;
                    cout << "Longueur : " << howMany << endl;
                    return true;
                }
                else
                    if (count == 4)
                    {
                        pos.abs = lig - count;  // ligne de départ
                        pos.ord = col;          // colonne
                        howMany = count;
                        cout << "\nSuite detectée !" << endl;
                        cout << "Début en ligne : " << pos.abs
                             << ", colonne : " << pos.ord << endl;
                        cout << "Longueur : " << howMany << endl;
                        return true;
                    }
                    else
                        if (count == grid.size())
                        {
                            pos.abs = lig - count;  // ligne de départ
                            pos.ord = col;          // colonne
                            howMany = count;
                            cout << "\nSuite detectée !" << endl;
                            cout << "Début en ligne : " << pos.abs
                                 << ", colonne : " << pos.ord << endl;
                            cout << "Longueur : " << howMany << endl;
                            return true;
                        }
                count = 1;
            }
        }
    }
    return false; // aucune suite trouvée
}
void removalInColumn(mat & grid, const maPosition & pos, unsigned howMany)
{
    unsigned Kimpossible = 99;
    //  Suppression : on remplace les cases par Kimpossible
    for (unsigned i = 0; i < howMany; i=i+1)
    {
        grid[pos.abs + i][pos.ord] = Kimpossible;
    }

}
void truecolumn( mat & grid, maPosition & pos, unsigned & howMany)
{
    while(atLeastThreeInAColumn(grid, pos, howMany))
    {
        removalInColumn(grid,pos,howMany);
        pos.ord++;
    }
}
bool atLeastThreeInARow(const mat & grid, maPosition & pos, unsigned & howMany)
{
    for (unsigned lig = 0; lig < grid.size(); lig=lig+1)
    {
        unsigned count = 1;
        for (unsigned col = 1; col < grid.size(); col=col+1)
        {

            if (grid[lig][col] == grid[lig][col-1])
            {
                count=count+1;

            }
            
            
                if (count == 3)
                {
                    cout<<"bonbobn";
                    pos.ord = col - count;          // colonne
                    howMany = count;

                    cout << "\nSuite detectée !" << endl;
                    cout << "Début en ligne : " << lig
                         << ", colonne : " << pos.ord << endl;
                    cout << "Longueur : " << howMany << endl;
                    return true;
                }
                else
                    if (count == 4)
                    {
                        pos.ord = col- count;;     // colonne
                        howMany = count;
                        cout << "\nSuite detectée !" << endl;
                        cout << "Début en ligne : " << lig
                             << ", colonne : " << pos.ord << endl;
                        cout << "Longueur : " << howMany << endl;
                        return true;
                    }
                    else
                        if (count == grid.size())
                        {
                            pos.ord = col- count;          // colonne
                            howMany = count;
                            cout << "\nSuite detectée !" << endl;
                            cout << "Début en ligne : " << lig
                                 << ", colonne : " << pos.ord << endl;
                            cout << "Longueur : " << howMany << endl;
                            return true;
                        }
                 count = 1;
            
        }
    }
    return false;
}

void removalInRow(mat & grid, const maPosition & pos, unsigned howMany)
{
    unsigned Kimpossible = 99;

    // Pour chaque colonne de la suite
    for (unsigned col = pos.ord; col < pos.ord + howMany; col=col+1)
    {
        // Décalage d'une ligne vers le haut (les valeurs de lig-1 viennent à lig)
        if (pos.abs > 0)
            grid[pos.abs][col] = grid[pos.abs - 1][col];
        else
            grid[pos.abs][col] = Kimpossible; // si c'est la première ligne

        // On met la case du dessus à Kimpossible
        if (pos.abs > 0)
            grid[pos.abs - 1][col] = Kimpossible;
    }
}
void trueRow(mat & grid, maPosition & pos, unsigned & howMany)
   {
    while(atLeastThreeInARow(grid, pos, howMany))
    {
        removalInRow(grid,pos,howMany);
        //pos.abs++;
    }
   }

int main()
{        mat grid; // Création d'une grille
    initGrid(grid, 5);
    displayGrid(grid);
    while(true)
    {
        char direction;
        maPosition pos;
        makeAMove(grid,pos,direction);
        displayGrid(grid);
        unsigned howMany;
        truecolumn(grid,pos,howMany);
        trueRow(grid,pos,howMany);
        displayGrid(grid);
    }
    return 0;
}