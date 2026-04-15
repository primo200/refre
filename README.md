#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/types.h>
#include <sys/socket.h>
#include <netinet/in.h>
#include <unistd.h>
#include <netdb.h>
#include <ctype.h>
#include <time.h>

// Compiler instruction
// gcc -o server serverSide.c
// ./server [port number]

// Group of variables for all the chicken characters
struct chicken{
    int id;
    char name[50];
    char chickenClass[10];
    int health; // Default value = 100
    int energy; // Default value = 5
    char passive[150];
    char skillOne[50];
    char skillTwo[50]; // Defend or Defence skill
    char skillThree[50];
    int skillOneDmg;
    int skillTwoINT; // BOOLEAN
    int skillThreeDmg;
    int skillOneEnergy; // Skill One Energy Requirement
    int skillTwoEnergy; // Skill Two Energy Requirement
    int skillThreeEnergy; // Skill Three Energy Requirement
    float dodgeProbability; // Default value = 0; This is placed for specific class or chickens
    float damageMitigation; // Default value = 0; This is placed so that the damage dealt by chickens are not the same for different chickens.
};
struct chicken manokNiSanPedro = {
    1,
    "Blessed Chicken of Saint Peter",
    "Support",
    100,
    5,
    "[The Blessed One]\n\tBlessing of Saint Peter - +5 HP Regeneration",
    "Scratch",
    "Holy Shield",
    "Healing for Everything",
    10,
    0,
    50,
    1,
    2,
    12,
    0,
    0
};
struct chicken pabo = {
    2,
    "Overcooked Turkey",
    "Tank",
    150,
    5,
    "Plus Health - Higher Base Health",
    "Scratch",
    "Feather Shield",
    "Tiktilaok",
    10,
    0,
    40,
    1,
    2,
    8,
    0,
    0.15,
};
struct chicken itik = {
    3,
    "The White Duck",
    "Assassin",
    80,
    5,
    "The white wings of Duck - [+30\%] Dodge Probability",
    "Scratch",
    "Flying Defend",
    "Twister Attack",
    25,
    0,
    70,
    1,
    2,
    10,
    0.30,
    0
};
struct chicken fortyFiveDays = {
    4,
    "Broiler Chick",
    "Fighter",
    100,
    10,
    "Rapid Growth - Higher Base Energy",
    "Scratch",
    "Flying Defend",
    "Adidas Gigantification: Scratch",
    15,
    0,
    50,
    1,
    2,
    8,
    0,
    0.08
};
struct chicken RGB = {
    5,
    "Colored Sisiw",
    "Assassin",
    10,
    100,
    "The forbidden instant death by explosion\n\t-Dies after using ultimate skill-",
    "Scratch",
    "Blinding RGB feathers",
    "One for all, All for One: Allah Huakbar",
    1,
    0,
    3000,
    1,
    2,
    50,
    0,
    0
};
struct chicken bulik = {
    6,
    "Golden Chicken",
    "Fighter",
    100,
    5,
    "[The OG derby fighter]\n\tAvenging Strike - Can cause damage after getting attacked",
    "Tari Strike",
    "Flying Defense",
    "Art of Derby: Deadly Tari Slash",
    20,
    0,
    50,
    1,
    2,
    10,
    0.15,
    0.05
};
struct chicken talisayin = {
    7,
    "Silver Chicken",
    "Fighter",
    100,
    5,
    "[The OG derby fighter]\n\tRage Art - [+10\%] damage",
    "Tari Strike",
    "Flying Defense",
    "Rage Art of Derby: Multiple Tari Strikes",
    20,
    0,
    65,
    1,
    2,
    10,
    0.15,
    0.05
};
struct chicken sarimanok = {
    8080,
    "Heavenly Chicken",
    "Mythical",
    2000,
    2000,
    "[THE HONORED ONE]\n\tHeavenly Adidas - [+50\%] Damage\n\tHeavenly Feet - [+50\%] Dodge Probability\n\tHeavenly Feathers - [+20\%] Damage Mitigation",
    "Cosmic Wing of Doom",
    "Heavenly flight of the Heavenly Chicken",
    "Heavenly Judgement of Light - InstaKill",
    60,
    0,
    5000,
    100,
    50,
    450,
    0.50,
    0.35
};  

// Function Declarations Only - Function Descriptions are after the main(){}
// Socket functions Declarations ---------------------
int listener(int portNo); // Function for listener checking connections
int getClientSock(int server_sock); // Function for connecting client
void die_with_error(char *error_msg);
void sendClientMsg(int client_sock, char * msg); // Function for sending flags/msgs to client for next move
void getClientMsg(int client_sock, char * msg); // Gets the flags/Messages from the client for next move

// Game Proper Functions Declarations --------------------

void sendServerRound(int client_sock, int round);
void getMove(int client_sock, char * buffer); // Gets the player's move FROM the CLIENT
void sendClientChickUpdate(int client_sock, struct chicken opponentChickenArsenal[3], struct chicken myChickenArsenal[3]); // Gets the UPDATED HEALTH of personal chicken after attack
void getClientChickUpdate(int client_sock, struct chicken playerChickenArsenal[3], struct chicken opponentChickenArsenal[3]); // Sends the UPDATED HEALTH of the opponent's chicken after attack
void sendChickenToClient(int client_sock, struct chicken client[3]); // Pass NAME and HEALTH of the player's chickens to the CLIENT
void getClientChickenInfo(int client_sock, struct chicken client[3]); // Get NAME and HEALTH of the player's chickens FROM the CLIENT
void displayChickenSelect(); // UI for selecting chickens
void chickenConfirmation(); // BASIC UI
void displayChickenInfo(struct chicken chick); // BASIC UI displaying the specified chicken
void displayChickAttributes(struct chicken opponentChickenArsenal[3]); // BASIC UI displaying the NAME and HEALTH of the opponents chickens
int checkDuplicateChicken(struct chicken Chicks[3], int chickenId, int count); // checks for duplicates in arsenal of chicken
void playerChickenSelect(struct chicken playerChickenArsenal[3]); // Function for choosing the three(3) chickens
void sendMove(int client_sock, char buffer[256]); // Sends the player's move FROM the SERVER to the CLIENT
void updateAttributes(struct chicken playerChickenArsenal[3]); // basic game function
void healthRegen(struct chicken playerChickenArsenal[3]);
int checkWin(int client_sock, struct chicken myChickenArsenal[3], struct chicken opponentChickenArsenal[3]);
int isEnergyEnough(struct chicken chick1, int action); // Game function
int isChickenAlive(struct chicken chick1); // Basic boolean for checking if personal chicken is still alive
int dmgMitigation(int damage, float mitigation); // Function for damage mitigation mechanics
int preventNegativeHealth(int health, int damage); // Function to prevent negative health
int dodgeProb(float dodge); // Function for dodge probability mechanics
void attack(int client_sock, struct chicken playerChickenArsenal[3], struct chicken opponentChickenArsenal[3], int action, int chick1, int chick2); // ATTACK
void serverTurn(int client_sock, struct chicken playerChickenArsenal[3], struct chicken opponentChickenArsenal[3]); // MAIN GAME FUNCTION
void catAtkMove(char * buffer, char * name, char * move, char * enemy, int health); // Function to join sentences
void catSpecialMove(char * buffer, char * name, char * move); // Function to join sentences
void catDefMove(char * buffer, char * name, char * move); // Function to join sentences

void scratch();
void scratchSend(char * buffer);
void tariStrike();
void tariStrikeSend(char * buffer);
void holyShield();
void holyShieldSend(char * buffer);
void featherShield();
void featherShieldSend(char * buffer);
void flyingDefense();
void flyingDefenseSend(char * buffer);
void blindingRGB();
void blindingRGBSend(char * buffer);

void ultimateStpeter();
void ultimateStpeterSend(char * buffer);
void ultimatePabo();
void ultimatePaboSend(char * buffer);
void ultimatePato();
void ultimatePatoSend(char * buffer);
void ultimateBroiler();
void ultimateBroilerSend(char * buffer);
void ultimateRGB();
void ultimateRGBSend(char * buffer);
void ultimateGoldenchicken();
void ultimateGoldenchickenSend(char * buffer);
void ultimateTalisayin();
void ultimateTalisayinSend(char * buffer);

int main(int argc, char *argv[]){
    srand(time(NULL));

    if (argc < 2) {
            printf("Usage: %s port_no", argv[0]);
            exit(1);
    }
    char buffer[1200];
    char msg[5];
    int n;
    int serverSocket = listener(atoi(argv[1]));
    int clientSocket = getClientSock(serverSocket);
    printf("Client Found!!\n");
printf(" +=======================================================================================================================+ \n");
printf(" |                                                       WELCOME TO                                                      | \n");
printf(" |   o        o    o o o    o       o   o o o o   o    o    o o o    o    o  o       o    o  o    o o o o    o o o o     | \n");
printf(" |   o o    o o  o       o  o o     o  o          o   o   o       o  o   o   o o     o  o      o  o       o  o       o   | \n");
printf(" |   o   o    o  o o o o o  o   o   o  o  o o o   o o     o o o o o  o o     o   o   o  o      o  o  o o o   o  o o o    | \n");
printf(" |   o        o  o       o  o     o o  o       o  o   o   o       o  o   o   o     o o  o      o  o     o    o     o     | \n");
printf(" |   o        o  o       o  o       o   o  o o    o    o  o       o  o    o  o       o    o  o    o       o  o       o   | \n");
printf(" |                                                                                                                       | \n");
printf(" +=======================================================================================================================+ \n");

    struct chicken myChickenArsenal[3]; // This is the array of structures that contains the three(3) chosen chickens of the player in server
    struct chicken opponentChickenArsenal[3]; // This is the array of structures that contains the three(3) chosen chickens of the player in client
    
    int round = 0;
    int gameover = 0;

    printf("Waiting for client to choose their chickens\n");
    getClientChickenInfo(clientSocket, opponentChickenArsenal);
    playerChickenSelect(myChickenArsenal);
    
        // Display the chosen chickens of the player
        printf("The Chickens you have selected are:\n");
        for (int i = 0; i < 3; i++){
            displayChickenInfo(myChickenArsenal[i]);
        }

    sendChickenToClient(clientSocket, myChickenArsenal);

    //GAME PROPER ------------------------------
    printf("\nThe Game is Starting......\n");
    while (!gameover){

        if ((round+1)%5 == 0){
            sendClientMsg(clientSocket, "FIVE");
            healthRegen(myChickenArsenal);
            sendClientChickUpdate(clientSocket, opponentChickenArsenal, myChickenArsenal);
            getClientChickUpdate(clientSocket, myChickenArsenal, opponentChickenArsenal);
        }

        if (round % 2 != 0){
            int choice;
            sendClientMsg(clientSocket,"HALT");
            printf("\nYour Turn!\n");
            printf("1. Attack\n2. Skip Turn\n3. Surrender\nInput: ");
            scanf("%d", &choice);
                switch (choice){
                    case 1:
                        sendClientMsg(clientSocket, "WAIT");
                        serverTurn(clientSocket, myChickenArsenal, opponentChickenArsenal);
                        sendClientChickUpdate(clientSocket, opponentChickenArsenal, myChickenArsenal);
                        break;
        
                    case 2:
                        printf("\nI SKIPPED A TURN\n");
                        sendClientMsg(clientSocket, "SKIP");
                        break;
        
                    case 3:
                        printf("\nI SURRENDER\n");
                        sendClientMsg(clientSocket, "SNDR");
                        sleep(0.5);
                        gameover = 1;
                        break;
        
                    default:
                        printf("Invalid Choice\n");
                        break;
                }
            updateAttributes(myChickenArsenal);
        }
        else {
            printf("\n\nYour Chickens: \n");
            displayChickAttributes(myChickenArsenal);
            printf("\nOpponent's Chickens: \n");
            displayChickAttributes(opponentChickenArsenal);
            printf("\nWaiting for the enemy to move.....\n");
            sendClientMsg(clientSocket, "TURN");

            getClientMsg(clientSocket, msg);
                if (!strcmp(msg, "SNDR")){
                    gameover = 1;
                    sendClientMsg(clientSocket, "ISRD");
                    printf("\nYOU WON ----- The enemy surrendered!!\n");
                }
                else if (!strcmp(msg, "SKIP")){
                    printf("The enemy skipped a turn\n");
                }
                else {
                    getMove(clientSocket, buffer);
                    getClientChickUpdate(clientSocket, myChickenArsenal, opponentChickenArsenal);
                }
        }

        round++;

        if (checkWin(clientSocket, myChickenArsenal, opponentChickenArsenal)){
            break;
        }
        
    }

    printf("------- Game Over -------\n");
    printf("Closing the connection....\n");
    sleep(0.5);
    close(clientSocket);
    close(serverSocket);
};

// Socket Function definitions -----------------
int listener(int port_no){

    int server_sock;
    char buffer[256];
    struct sockaddr_in server_addr;

    printf("Server starting ...\n");
    // Create a socket for incoming connections
    server_sock = socket(AF_INET, SOCK_STREAM, 0);
        if (server_sock < 0) 
        die_with_error("Error: socket() Failed.");

    // Bind socket to a port

    bzero((char *) &server_addr, sizeof(server_addr));
    server_addr.sin_family = AF_INET; // Internet address 
    server_addr.sin_addr.s_addr = INADDR_ANY; // Any incoming interface
    server_addr.sin_port = htons(port_no); // Local port
    
        if (bind(server_sock, (struct sockaddr *) &server_addr, sizeof(server_addr)) < 0) 
        die_with_error("Error: bind() Failed.");

    //DEBUG
    printf("Server listening to port %d ...\n", port_no); 
    return server_sock;
        
};

int getClientSock(int server_sock){

    int client_sock, client_size;
    struct sockaddr_in client_addr;

    // Mark the socket so it will listen for incoming connections
    listen(server_sock, 10);
    printf("Waiting for connection(s) ...\n");

    // Accept new connection
    client_size = sizeof(client_addr);
    client_sock = accept(server_sock, (struct sockaddr *) &client_addr, &client_size);
    if (client_sock < 0) 
        die_with_error("Error: accept() Failed.");

    return client_sock;
};

void die_with_error(char *error_msg){
    printf("%s", error_msg);
    exit(-1);
};

void sendClientMsg(int client_sock, char * msg){
    int n = send(client_sock, msg, strlen(msg), 0);
    if (n < 0) die_with_error("Error: send() Failed.");

};

void getClientMsg(int client_sock, char * msg){  
    bzero(msg, 5);
    int n = recv(client_sock, msg, 4, 0);
        if (n < 0 || n != 4) {
            die_with_error("Error: recv() Failed.");
        };
};

// GAME PROPER Function definitions --------------
void getMove(int socket, char * buffer){
    bzero(buffer, 1200);
    int n = recv(socket, buffer, 1199, 0);
        if (n < 0) die_with_error("Error: RECV() Failed.");

    printf("\nClient > %s\n", buffer);
    sleep(1);
};

void sendClientChickUpdate(int client_sock, struct chicken opponentChickenArsenal[3], struct chicken myChickenArsenal[3]){
    for (int i = 0; i < 3; i++){
        int h = send(client_sock, &opponentChickenArsenal[i].health, sizeof(int), 0);
            if (h < 0) die_with_error("Error: send() Failed.");

        int h2 = send(client_sock, &myChickenArsenal[i].health, sizeof(int), 0);
            if (h < 0) die_with_error("Error: send() Failed.");

        int n = send(client_sock, &opponentChickenArsenal[i].skillTwoINT, sizeof(int), 0);
            if (n < 0) die_with_error("Error: send() Failed.");
        
        int n2 = send(client_sock, &myChickenArsenal[i].skillTwoINT, sizeof(int), 0);
            if (n < 0) die_with_error("Error: send() Failed.");
    };
};

void getClientChickUpdate(int client_sock, struct chicken myChickenArsenal[3], struct chicken opponentChickenArsenal[3]){
    int newChickenHealth, newINT = 0;
    for (int i = 0; i < 3; i++){

        int h = recv(client_sock, &newChickenHealth, sizeof(int), 0);
            if (h < 0 || h != sizeof(int)){
                die_with_error("Error: RECV() Failed.");
            }
        myChickenArsenal[i].health = newChickenHealth;

        int h2 = recv(client_sock, &newChickenHealth, sizeof(int), 0);
            if (h2 < 0 || h2 != sizeof(int)){
                die_with_error("Error: RECV() Failed.");
            }
        opponentChickenArsenal[i].health = newChickenHealth;

        int n = recv(client_sock, &newINT, sizeof(int), 0);
            if (n < 0 || n != sizeof(int)){
                die_with_error("Error: RECV() Failed.");
            }
        myChickenArsenal[i].skillTwoINT = newINT;

        int n2 = recv(client_sock, &newINT, sizeof(int), 0);
            if (n2 < 0 || n2 != sizeof(int)){
                die_with_error("Error: RECV() Failed.");
            }
        opponentChickenArsenal[i].skillTwoINT = newINT;
    }

};

void sendChickenToClient(int client_sock, struct chicken playerChickenArsenal[3]){
    for (int i = 0; i < 3; i++){
        int h = send(client_sock, &playerChickenArsenal[i].id, sizeof(int), 0);
            if (h < 0) die_with_error("Error: send() Failed.");
    };
};

void getClientChickenInfo(int client_sock, struct chicken opponentChickenArsenal[3]){
    int id = 0;
    for (int i = 0; i < 3; i++){

        int h = recv(client_sock, &id, sizeof(int), 0);
        if (h < 0) die_with_error("Error: recv() Failed.");
        
        switch (id){
            case 1:
                opponentChickenArsenal[i] = manokNiSanPedro;
                break;

            case 2:
                opponentChickenArsenal[i] = pabo;
                break;
                
            case 3:
                opponentChickenArsenal[i] = itik;
                break;
    
            case 4:
                opponentChickenArsenal[i] = fortyFiveDays;
                break;
    
            case 5:
                opponentChickenArsenal[i] = RGB;
                break;
    
            case 6:
                opponentChickenArsenal[i] = bulik;
                break;
    
            case 7:
                opponentChickenArsenal[i] = talisayin;
                break;
                
            case 8080:
                opponentChickenArsenal[i] = sarimanok;
                break;
        }
    }
};

void displayChickenSelect(){

    printf("\nChicken Selection: \n");
    printf("View the description and attributes of the chicken by entering your desired chicken's number\n");
    printf("1. Blessed Chicken of Saint Peter\n");
    printf("2. Overcooked Turkey\n");
    printf("3. The White Duck\n");
    printf("4. Broiler Chick\n");
    printf("5. Colored Sisiw\n");
    printf("6. Golden Chicken\n");
    printf("7. Silver Chicken\n");
    printf("Input: ");

};

void chickenConfirmation(){
    printf("\n(Y) to add this chicken in your arsenal || (B) to return\n");
    printf("Input: ");
};

void displayChickenInfo(struct chicken chick){

    printf("\nName: %s\n", chick.name);
    printf("Class: %s\n", chick.chickenClass);
    printf("Health: %d\n", chick.health);
    printf("Energy: %d\n", chick.energy);
    printf("Passive: %s\n", chick.passive);
    printf("Action 1: %s, \tEnergy Required: %d\n", chick.skillOne, chick.skillOneEnergy);
    printf("Action 2: %s, \tEnergy Required: %d\n", chick.skillTwo, chick.skillTwoEnergy);
    printf("Action 3: %s, \tEnergy Required: %d\n\n", chick.skillThree, chick.skillThreeEnergy);

	switch (chick.id){
	    case 1:
    printf(" +======================================+  \n");
    printf(" |    BLESSED CHICKEN OF SAINT PETER    |  \n");
    printf(" +======================================+  \n");
    printf("⠀ ⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢀⠀⠀⠀ \n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢀⣀⣕⣀⡀⠀\n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢠⢶⣉⣉⣉⣘⡄⠀⠀⠀⡇⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⣆⠀⠀⠀⠸⠿⠀⢣⡀⠀⡇⠀⠀⠀\n");
    printf("⠀⠀⢀⣀⡀⠀⠀⢘⠒⠤⣀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠙⠲⢤⣀⣠⡞⠉⠁ ⠨⠀⠀⠀ \n");
    printf("⠀⠀⠀⣠⠬⠷⠌⣉⡓⣲⠤⣇⡀⢀⣀⣀⣀⣠⠤⠤⠤⠇⠀⠀⠧⣄⣀⣀⣀⡇⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠈⣉⠷⠆⡜⢁⣧⠌⡼⠋⠀⠀⠀⠀⠀⢀⣠⠤⡀⠀⠀⠀⠀⢳ ⢸⠀⠀⠀ \n");
    printf("⠀⠀⠀⢛⡭⠟⠀⢹⠈⡇⢣⡇⠀⠀⠀⠀⡤⢞⢡⡰⡄⠆⠀⠀⠀⠀⠀⡏ ⢸⠀⠀⠀ \n");
    printf("⠀⠀⠛⠉⠉⡽⠈⠉⣿⠚⡇⠀⠀⠠⣞⣘⣘⣞⣡⠶⠁⠀⠀⠀  ⠖⠀  ⡇⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠀⠀⠓⡪⠝⠁⣀⠽⣄⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢠⠞⠀⠀⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠀⠀⠛⣮⠿⠛⠁⠀⠀⠉⠓⠲⠤⠤⡤⠶⠟⠑⡏⠁⠀⠀⠀⠀⠀⠀⠀⠀⠀\n");
    printf("⠀⠀ ⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢸⠀⠀⠀⠀⢹⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ \n");
    printf("⠀⠀⠀⠀⠀⠀ ⠀⠀⠀⠀⠀⠀⠀⠀⠀⢀⣸⢄⡀⠀⣠⡵⡶⠦⠀⠀⠀⠀⠀⠀⠀⠀ \n");
    printf("⠀⠀⠀⠀⠀ ⠀⠀⠀⠀⠀⠀⠀⠀⠀⠈⠉⠸⠃⠈⠉⠀⠀⠇⠀⠀⠀⠀⠀⠀⠀⠀⠀ \n");
                break;

            case 2:
    printf("      +=========================+     \n");
    printf("      |    OVERCOOKED TURKEY    |     \n");
    printf("      +=========================+     \n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⣄⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠠⠤⣄⠈⢆⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠉⣉⡶⠿⢽⢶⣉⣉⣉⣘⡄⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⣇⠀⠀⠀⠸⠿⠀⢣⡀⠀⠀⠀\n");
    printf("⠀⠀⠀⢀⣀⡀⠀⠀⢘⠒⠤⣀⠀⠀⠀⠀⠀⠀⠀⠙⠲⢤⣀⣠⡞⠉⠁⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⣠⠬⠷⠌⣉⡓⣲⠤⣇⡀⢀⣀⣀⣀⣠⠤⠤⠤⠇⠀⠀⠧⣄⡀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠈⣉⠷⠆⡜⢁⣧⠌⡼⠋⠀⠀⠀⠀⠀⢀⣠⠤⡀⠀⠀⠀⠀⢳⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⢛⡭⠟⠀⢹⠈⡇⢣⡇⠀⠀⠀⠀⡤⢞⢡⡰⡄⠆⠀⠀⠀⠀⠀⡇⠀⠀\n");
    printf("⠀⠀⠀⠀⠛⠉⠉⡽⠈⠉⣿⠚⡇⠀⠀⠠⣞⣘⣘⣞⣡⠶⠁⠀⠀⠀⠀⠒⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠓⡪⠝⠁⣀⠽⣄⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢠⠞⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠛⣮⠿⠛⠁⠀⠀⠉⠓⠲⠤⠤⡤⠶⠟⠑  ⡏⠁⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢸⠀⠀⠀⢹⠀⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢀⣸⢄⡀⠀⣠⡵⡶⠦⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠈⠉⠸⠃⠈⠉⠀⠀⠇⠀⠀⠀⠀\n");
                break;
                
            case 3:
    printf("      +======================+  \n");
    printf("      |    THE WHITE DUCK    |  \n");
    printf("      +======================+  \n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢀⠏⠓⠋⠉⢣⠀⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⡇⠀⠀⠀⠯⠇⢘⣀⡀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠀⠀⢀⡠⠴⠒⠒⠳⢄⣀⣀⡠⡤⠒⠁⠀⠀⠀   \n");
    printf("⠀⠀⠀⠀⠀⠀⡰⠃⠀⠀⠀⣀⡤⢲⠀⠀⠀⠀⡇⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠀⠀⢹⠸⡉⠉⠉⠀⠀⣸⠀⠀⠀⣸⠁⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠀  ⠀⠓⢄⠉⠉⠉⠉⠁⢀⡴⠋⠀⠀⠀⠀⠀⠀ \n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠀ ⠀⢈⣉⣏⠉⠉⢻⠀⠀⠀⠀   ⠀⠀ \n");
    printf("⠀⠀⠀⠀⠀⠀⠀ ⠀⠀⠹⠟⠉⠀⠙⠻⠛⠃             \n");
                break;
    
            case 4:
     printf("      +=========================+     \n");
    printf("      |      BROILER CHICKEN    |     \n");
    printf("      +=========================+     \n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⣤⣀⢰⢦⣀⣴⡀⢀⠀⠀⠀⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠘⡄⠉⠀⠉⠀⠋⢹⠀⠀⠀⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢉⠔⠉⠉⠉⠘⡄⠀⠀⠀⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⣇⠀⠀⠀⠸⠿⠀⠣⡀⠀⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⢀⣀⡀⠀⠀⢘⠒⠤⣀⠀⠀⠀⠀⠀⠀⠀⠙⠲⢤⣀⣀⣀⣀⣐⣒⠗⠀⠀⠀⠀ \n");
    printf("⠀⠀⠀⣠⠬⠷⠌⣉⡓⣲⠤⣇⡀⢀⣀⣀⣀⣠⠤⠤⠤⠇⠀⠀⠧⣄⡀⠀⠀⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠈⣉⠷⠆⡜⢁⣧⠌⡼⠋⠀⠀⠀⠀⠀⢀⣠⠤⡀⠀⠀⠀⠀⠀⢳⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⢛⡭⠟⠀⢹⠈⡇⢣⡇⠀⠀⠀⠀⡤⢞⢡⡰⡄⠆⠀⠀⠀⠀⠀⡇⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠛⠉⠉⡽⠈⠉⣿⠚⡇⠀⠀⠠⣞⣘⣘⣞⣡⠶⠁⠀⠀⠀⠀⠒⠀⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠓⡪⠝⠁⣀⠽⣄⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢠⠞⠀⠀⠀⠀⠀⠀ \n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠛⣮⠿⠛⠁⠀⠀⠉⠓⠲⠤⠤⡤⠶⠟⠑⡏⠁⠀⠀⠀⠀⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢸⠀⠀⠀⢹⠀⠀⠀⠀⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢀⣸⢄⡀⠀⣠⡵⡶⠦⠀⠀⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠈⠉⠸⠃⠈⠉⠀⠀⠇⠀⠀⠀⠀⠀⠀⠀\n");
                break;
    
            case 5:
    printf("    +===================+  \n");
    printf("    |   COLORED SISIW   |  \n");
    printf("    +===================+  \n");
    printf(" ⠀          ⡏⠩⢧⠤⠀⠀⠀⠀⠀⠀⠀  \n");
    printf("          ⢠⠤⠽⢒⡇⠀⠀⠀⠀⠀⠀⠀⠀⠀\n");
    printf("          ⠸⣄⣀⣼⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀\n");
    printf("⠀         ⢀⣇⡤⡧⠤⠀⠀⠀⠀⠀⠀⠀   \n");
    printf("⠀        ⠀⠈⠀⠈⠀⠀⠀⠀⠀⠀⠀⠀    \n");
                break;
    
            case 6:
    printf("       +=========================+           \n");
    printf("       |     GOLDEN CHICKEN      |           \n");
    printf("       +=========================+           \n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢀⠔⠉⠉⠉⠘⡄⠀⠀⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⡇⠀⠀⠀⠸⠽⠀⠣⡀⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⢀⣀⡀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢸⠀⠀⠀⠀⠀⠀⠀⠀⢒⠗⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⣠⠬⠷⠌⠉⠓⠲⠤⣄⡀⢀⣀⣀⣀⣠⠤⠔⠁⠀⠀⠀⠀⠀⠀    ⠀⠀⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠈⣉⠷⠆⠀⠀⠀⠀⡼⠋⠀⠀⠀⠀⠀⢀⣠⠤⡀⠀⠀⠀⠀⠀⢠⠁⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⢛⡭⠟⠀⠀⠀⠀⠀⡇⠀⠀⠀⠀⡤⢞⢡⡰⡄⠆⠀⠀⠀⠀⠀⡇⠀⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠛⠉⠉⡽⠀⠀⠀⠀⡇⠀⠀⠠⣞⣘⣘⣞⣡⠶⠁⠀⠀⠀⠀⠒⠀⠀⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠓⡪⠝⠁⣀⠽⣄⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢠⠞⠀⠀⠀⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠛⣮⠿⠛⠁⠀⠀⠉⠓⠲⠤⠤⡤⠶⠟⠑⡏⠁⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢸⠀⠀⠀⢹⠀⠀⠀⠀⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢀⣸⢄⡀⠀⣠⡵⡶⠦⠀⠀⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠈⠉⠸⠃⠈⠉⠀⠀⠇⠀⠀⠀⠀⠀⠀⠀⠀\n");
                break;
    
            case 7:
    printf("        +=========================+           \n");
    printf("        |      SILVER CHICKEN     |           \n");
    printf("        +=========================+           \n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⣤⣀⢰⢦⣀⣴⡀⢀⠀⠀⠀⠀⠀    ⠀\n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠘⡄⠉⠀⠉⠀⠋⢹⠀⠀⠀⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢉⠔⠉⠉⠉⠘⡄⠀⠀⠀⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⡇⠀⠀⠀⠸⠽⠀⠣⡀⠀⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⢀⣀⡀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢸⠀⠀⠀⠀⠀⠀⠀⠐⢒⠗⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⣠⠬⠷⠌⠉⠓⠲⠤⣄⡀⢀⣀⣀⣀⣠⠤⠔⠁⠀⠀                           \n");
    printf("⠀⠀⠀⠀⠈⣉⠷⠆⠀⠀⠀⠀⡼⠋⠀⠀⠀⠀⠀⢀⣠⠤⡀⠀⠀⠀⠀⠀⢠⠁⠀⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⢛⡭⠟⠀⠀⠀⠀⠀⡇⠀⠀⠀⠀⡤⢞⢡⡰⡄⠆⠀⠀⠀⠀⠀⡇⠀⠀⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠛⠉⠉⡽⠀⠀⠀⠀⡇⠀⠀⠠⣞⣘⣘⣞⣡⠶⠁⠀⠀⠀⠀⠒⠀⠀⠀⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠓⡪⠝⠁⣀⠽⣄⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢠⠞⠀⠀⠀⠀⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠛⣮⠿⠛⠁⠀⠀⠉⠓⠲⠤⠤⡤⠶⠟⠑⡏⠁⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢸⠀⠀⠀⢹⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢀⣸⢄⡀⠀⣠⡵⡶⠦⠀⠀⠀⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠈⠉⠸⠃⠈⠉⠀⠀⠇⠀⠀⠀⠀⠀⠀⠀⠀⠀\n");
                break;
                
            case 8080:
                break;
	}
};

void displayChickAttributes(struct chicken Chicks[3]){
    for (int i = 0; i < 3; i++){
        printf("( %d ) %s, Health: %d\n", i+1, Chicks[i].name, Chicks[i].health);
    };
};

int checkDuplicateChicken(struct chicken Chicks[3], int chickenId, int count){
    for (int i = 0; i < count; i++){
        if (Chicks[i].id == chickenId){
            printf("\nYou already have this chicken in your arsenal\n");
            printf("Please choose another\n");
            sleep(0.5);
            return 1;
        }
    }

    return 0;
}
// Player viewing and selection of exactly Three(3) Chickens
void playerChickenSelect(struct chicken playerChickenArsenal[3]){
    
    int selectChicken; // Variable for selecting what Chicken to view in the list
    char addToArsenal; // Variable holder for the user input to whether add the chicken in their arsenal
    int chickenCount = 0;
    
    do {

        displayChickenSelect();
        scanf("%d", &selectChicken);
        switch (selectChicken){
            case 1:
                if (checkDuplicateChicken(playerChickenArsenal, 1, chickenCount)){
                    break;
                }
                else {
                    displayChickenInfo(manokNiSanPedro);
                    chickenConfirmation();
                    scanf(" %c", &addToArsenal);
                    if (addToArsenal == 'y' || addToArsenal == 'Y'){ 
                        playerChickenArsenal[chickenCount] = manokNiSanPedro;
                        printf("Chicken has been successfully added to your arsenal\n");
                        chickenCount++;
                    };
                break;
                }
                
            case 2:
                if (checkDuplicateChicken(playerChickenArsenal, 2, chickenCount)){
                    break;
                }
                else {
                    displayChickenInfo(pabo);
                    chickenConfirmation();
                    scanf(" %c", &addToArsenal);
                        if (addToArsenal == 'y' || addToArsenal == 'Y'){
                            playerChickenArsenal[chickenCount] = pabo;
                            printf("Chicken has been successfully added to your arsenal\n");
                            chickenCount++;
                        };
                    break;
                }
            
            case 3:
                if (checkDuplicateChicken(playerChickenArsenal, 3, chickenCount)){
                    break;
                }
                displayChickenInfo(itik);
                chickenConfirmation();
                scanf(" %c", &addToArsenal);
                    if (addToArsenal == 'y' || addToArsenal == 'Y'){
                        playerChickenArsenal[chickenCount] = itik;
                        printf("Chicken has been successfully added to your arsenal\n");
                        chickenCount++;
                    };
                break;

            case 4:
                if (checkDuplicateChicken(playerChickenArsenal, 4, chickenCount)){
                    break;
                }
                displayChickenInfo(fortyFiveDays);
                chickenConfirmation();
                scanf(" %c", &addToArsenal);
                    if (addToArsenal == 'y' || addToArsenal == 'Y'){
                        playerChickenArsenal[chickenCount] = fortyFiveDays;
                        printf("Chicken has been successfully added to your arsenal\n");
                        chickenCount++;
                    };
                break;

            case 5:
                if (checkDuplicateChicken(playerChickenArsenal, 5, chickenCount)){
                    break;
                }
                displayChickenInfo(RGB);
                chickenConfirmation();
                scanf(" %c", &addToArsenal);
                    if (addToArsenal == 'y' || addToArsenal == 'Y'){
                        playerChickenArsenal[chickenCount] = RGB;
                        printf("Chicken has been successfully added to your arsenal\n");
                        chickenCount++;
                    };
                break;

            case 6:
                if (checkDuplicateChicken(playerChickenArsenal, 6, chickenCount)){
                    break;
                }
                displayChickenInfo(bulik);
                chickenConfirmation();
                scanf(" %c", &addToArsenal);
                    if (addToArsenal == 'y' || addToArsenal == 'Y'){
                        playerChickenArsenal[chickenCount] = bulik;
                        printf("Chicken has been successfully added to your arsenal\n");
                        chickenCount++;
                    };
                break;

            case 7:
                if (checkDuplicateChicken(playerChickenArsenal, 7, chickenCount)){
                    break;
                }
                displayChickenInfo(talisayin);
                chickenConfirmation();
                scanf(" %c", &addToArsenal);
                    if (addToArsenal == 'y' || addToArsenal == 'Y'){
                        playerChickenArsenal[chickenCount] = talisayin;
                        printf("Chicken has been successfully added to your arsenal\n");
                        chickenCount++;
                    };
                break;
            
            case 8080:
                if (checkDuplicateChicken(playerChickenArsenal, 8080, chickenCount)){
                    break;
                }
                displayChickenInfo(sarimanok);
                chickenConfirmation();
                scanf(" %c", &addToArsenal);
                    if (addToArsenal == 'y' || addToArsenal == 'Y'){
                        playerChickenArsenal[chickenCount] = sarimanok;
                        printf("Chicken has been successfully added to your arsenal\n");
                        chickenCount++;
                    };
                break;

            default:
                printf("Please Input a valid choice\n");
                break;
        }
        sleep(0.5);        
    } while (chickenCount != 3);
};

void sendMove(int client_sock, char buffer[1200]){
    sleep(0.8);
    int n = send(client_sock, buffer, 1199, 0);
    if (n < 0) die_with_error("Error: send() Failed.");
    bzero(buffer, 1200);

};

void updateAttributes(struct chicken playerChickenArsenal[3]){
    for (int i = 0; i < 3; i++){
        playerChickenArsenal[i].energy += 1;
    }
};

void healthRegen(struct chicken playerChickenArsenal[3]){
    for (int i = 0; i < 3; i++){
        if (playerChickenArsenal[i].id == 1 && playerChickenArsenal[i].health != 0){
            printf("\n\n-%s was blessed by Saint Peter +6 HP-\n", playerChickenArsenal[i].name);
            playerChickenArsenal[i].health += 6;
        }
    }
};

int checkWin(int client_sock, struct chicken myChickenArsenal[3], struct chicken opponentChickenArsenal[3]){
    int myHealth = 0;
    int enemyHealth = 0;
    for (int i = 0; i < 3; i++){
        myHealth += myChickenArsenal[i].health;
        enemyHealth += opponentChickenArsenal[i].health;
    }

    if (myHealth == 0){
        printf("YOU HAVE NO MORE CHICKENS ALIVE!!\nYOU LOSE!\n");
        sendClientMsg(client_sock, "UWIN");
        return 1;
    }
    else if (enemyHealth == 0){
        printf("YOU WON\n THE ENEMY CHICKENS ARE ALL DEAD\n");
        sendClientMsg(client_sock, "LOSE");
        return 1;
    }

    return 0;
};

int isEnergyEnough(struct chicken chick1, int action){
    switch (action){
        case 1:
            if (chick1.energy >= chick1.skillOneEnergy){
                return 1;
            }
            else {
                printf("Insufficient Energy\n");
                return 0;
            }
            break;

        case 2:
            if (chick1.energy >= chick1.skillTwoEnergy){
                return 1;
            }
            else {
                printf("Insufficient Energy\n");
                return 0;
            }
            break;

        case 3:
            if (chick1.energy >= chick1.skillThreeEnergy){
                return 1;
            }
            else {
                printf("Insufficient Energy\n");
                return 0;
            }
            break;

        default:
            printf("CHOOSE VALID OPTION\n");
            return 0;
            break;
        }
};

int isChickenAlive(struct chicken chick1){
    if (chick1.health <= 0){
        printf("That Chicken is already dead\n");
        printf("Choose another one\n");
        sleep(0.5);
        return 1;
    }
    else {
        return 0;
    }
};

int dmgMitigation(int damage, float mitigation){
    int newDamage = damage - (damage * mitigation);
    return newDamage;
}

int preventNegativeHealth(int health, int damage){
    if (damage > health){
        return 0;
    }
    else {
        return (health - damage);
    }
}

int dodgeProb(float dodge){
    int num = rand() % 10 + 1;
    if (num > dodge*10){
        return 1;
    }
    else {
        return 0;
    }
}

void attack(int client_sock, struct chicken playerChickenArsenal[3], struct chicken opponentChickenArsenal[3], int action, int chick1, int chick2){
    char buffer[1200];
    bzero(buffer, 1200);
    int newHEALTH, damage;
    switch (action){
        case 1:
            if (playerChickenArsenal[chick1].energy >= playerChickenArsenal[chick1].skillOneEnergy){
                int newENERGY = playerChickenArsenal[chick1].energy - playerChickenArsenal[chick1].skillOneEnergy;
                playerChickenArsenal[chick1].energy = newENERGY;
                switch (playerChickenArsenal[chick1].id)
                {
                case 1:
                    scratch();
                    scratchSend(buffer);
                    break;
                case 2:
                    scratch();
                    scratchSend(buffer);
                    break;
                case 3:
                    scratch();
                    scratchSend(buffer);
                    break;
                case 4:
                    scratch();
                    scratchSend(buffer);
                    break;
                case 5:
                    scratch();
                    scratchSend(buffer);
                    break;
                case 6:
                    tariStrike();
                    tariStrikeSend(buffer);
                    break;
                case 7:
                    tariStrike();
                    tariStrikeSend(buffer);
                    break;
                case 8080:
                    break;
                }
                if (opponentChickenArsenal[chick2].skillTwoINT > 0 && playerChickenArsenal[chick1].skillOneDmg < 3000){
                    catDefMove(buffer, opponentChickenArsenal[chick2].name, opponentChickenArsenal[chick2].skillTwo);
                    opponentChickenArsenal[chick2].skillTwoINT = 0;
                    sendMove(client_sock, buffer); 
            
                }
                else {
                    if (dodgeProb(opponentChickenArsenal[chick2].dodgeProbability)){
                        newHEALTH = preventNegativeHealth(opponentChickenArsenal[chick2].health, dmgMitigation(playerChickenArsenal[chick1].skillOneDmg, opponentChickenArsenal[chick2].damageMitigation));
                        damage = dmgMitigation(playerChickenArsenal[chick1].skillOneDmg, opponentChickenArsenal[chick2].damageMitigation);
                        opponentChickenArsenal[chick2].health = newHEALTH;
                        catAtkMove(buffer, playerChickenArsenal[chick1].name, playerChickenArsenal[chick1].skillOne, opponentChickenArsenal[chick2].name, damage);  
                        if(opponentChickenArsenal[chick2].id == 6 && playerChickenArsenal[chick1].skillThreeDmg < 200){
                            newHEALTH = preventNegativeHealth(playerChickenArsenal[chick1].health, dmgMitigation((playerChickenArsenal[chick1].skillOneDmg*0.4), playerChickenArsenal[chick1].damageMitigation));
                            playerChickenArsenal[chick1].health = newHEALTH;
                        }      
                        sendMove(client_sock, buffer); 
                    }
                    else{
                        catAtkMove(buffer, playerChickenArsenal[chick1].name, playerChickenArsenal[chick1].skillOne, opponentChickenArsenal[chick2].name, 0);  
                        printf("\n%s luckily dodged %s\n", opponentChickenArsenal[chick2].name, playerChickenArsenal[chick1].skillOne);
                        strcat(buffer, opponentChickenArsenal[chick2].name);
                        strcat(buffer, " luckily dodged the attack\n");
                        sendMove(client_sock, buffer); 
                    }
                }
            }
            playerChickenArsenal[chick1].skillTwoINT = 0;
            break;

        case 2:
            if (playerChickenArsenal[chick1].energy >= playerChickenArsenal[chick1].skillTwoEnergy){
                printf("\n%s used %s",playerChickenArsenal[chick1].name, playerChickenArsenal[chick1].skillTwo);
                catSpecialMove(buffer, playerChickenArsenal[chick1].name, playerChickenArsenal[chick1].skillTwo);
                switch (playerChickenArsenal[chick1].id)
                {
                case 1:
                    holyShield();
                    holyShieldSend(buffer);
                    break;
                case 2:
                    featherShield();
                    featherShieldSend(buffer);
                    break;
                case 3:
                    flyingDefense();
                    flyingDefenseSend(buffer);
                    break;
                case 4:
                    flyingDefense();
                    flyingDefenseSend(buffer);
                    break;
                case 5:
                    blindingRGB();
                    blindingRGBSend(buffer);
                    break;
                case 6:
                    flyingDefense();
                    flyingDefenseSend(buffer);
                    break;
                case 7:
                    flyingDefense();
                    flyingDefenseSend(buffer);
                    break;
                case 8080:
                    break;
                }

                int newENERGY = playerChickenArsenal[chick1].energy - playerChickenArsenal[chick1].skillTwoEnergy;
                playerChickenArsenal[chick1].energy = newENERGY;
                playerChickenArsenal[chick1].skillTwoINT = 1;
                sendMove(client_sock, buffer);
            }
            break;

        case 3:
            if(playerChickenArsenal[chick1].id == 1){ // FOR MANOK NI SAN PEDRO HEALING[BRUTE FORCE]
                playerChickenArsenal[0].health += 50;
                playerChickenArsenal[1].health += 50;
                playerChickenArsenal[2].health += 50;
                int newENERGY = playerChickenArsenal[chick1].energy - playerChickenArsenal[chick1].skillThreeEnergy;
                playerChickenArsenal[chick1].energy = newENERGY;
		
                printf("\n%s used %s ",playerChickenArsenal[chick1].name, playerChickenArsenal[chick1].skillThree);
                catSpecialMove(buffer, playerChickenArsenal[chick1].name, playerChickenArsenal[chick1].skillThree);
                ultimateStpeter();
                ultimateStpeterSend(buffer);
                sendMove(client_sock, buffer);
            }
            else {
                if (playerChickenArsenal[chick1].energy >= playerChickenArsenal[chick1].skillThreeEnergy){
                    int newENERGY = playerChickenArsenal[chick1].energy - playerChickenArsenal[chick1].skillThreeEnergy;
                    playerChickenArsenal[chick1].energy = newENERGY;
 
                    if (opponentChickenArsenal[chick2].skillTwoINT > 0 && playerChickenArsenal[chick1].skillThreeDmg < 3000){
                        catDefMove(buffer, opponentChickenArsenal[chick2].name, opponentChickenArsenal[chick2].skillTwo);
                        opponentChickenArsenal[chick2].skillTwoINT = 0;
                        sendMove(client_sock, buffer); 
                    }
                    else {
                        if (dodgeProb(opponentChickenArsenal[chick2].dodgeProbability)){
                            newHEALTH = preventNegativeHealth(opponentChickenArsenal[chick2].health, dmgMitigation(playerChickenArsenal[chick1].skillThreeDmg, opponentChickenArsenal[chick2].damageMitigation));
                            damage = dmgMitigation(playerChickenArsenal[chick1].skillThreeDmg, opponentChickenArsenal[chick2].damageMitigation);
                            opponentChickenArsenal[chick2].health = newHEALTH;
                            catAtkMove(buffer, playerChickenArsenal[chick1].name, playerChickenArsenal[chick1].skillThree, opponentChickenArsenal[chick2].name, damage);
                            switch (playerChickenArsenal[chick1].id){
                            	case 1: 
                            		break;
                            	case 2: 
                            		ultimatePabo();
                                    ultimatePaboSend(buffer);
                            		break;
                            	case 3: 
                            		ultimatePato();
                                    ultimatePatoSend(buffer);
                            		break;
                            	case 4: 
                            		ultimateBroiler();
                                    ultimateBroilerSend(buffer);
                            		break;
                            	case 5: 
                            		ultimateRGB();
                                    ultimateRGBSend(buffer);
                            		break;
                            	case 6: 
                            		ultimateGoldenchicken();
                                    ultimateGoldenchickenSend(buffer);
                            		break;
                            	case 7: 
                            		ultimateTalisayin();
                                    ultimateTalisayinSend(buffer);
                            		break;
                            	case 8080:
                            		break;
                            }
                                                 
                            if(opponentChickenArsenal[chick2].id == 6 && playerChickenArsenal[chick1].skillThreeDmg < 200){
                                    newHEALTH = preventNegativeHealth(playerChickenArsenal[chick1].health, dmgMitigation((playerChickenArsenal[chick1].skillThreeDmg*0.4), playerChickenArsenal[chick1].damageMitigation));
                                    playerChickenArsenal[chick1].health = newHEALTH;
                            }
                            sendMove(client_sock, buffer); 
                        }
                        else{
                            catAtkMove(buffer, playerChickenArsenal[chick1].name, playerChickenArsenal[chick1].skillThree, opponentChickenArsenal[chick2].name, 0);  
                            printf("\n%s luckily dodged %s\n", opponentChickenArsenal[chick2].name, playerChickenArsenal[chick1].skillThree);
                            strcat(buffer, opponentChickenArsenal[chick2].name);
                            strcat(buffer, " luckily dodged the attack\n");
                            sendMove(client_sock, buffer);                     
                        }
                        if (playerChickenArsenal[chick1].id == 5){
                            playerChickenArsenal[chick1].health = 0;
                        }
                    }
                }
            }
            playerChickenArsenal[chick1].skillTwoINT = 0;
            break;
    }
};

void serverTurn(int client_sock, struct chicken playerChickenArsenal[3], struct chicken opponentChickenArsenal[3]){

    int chickChoice, skillChoice, enemyChoice, newEnergy, newHealth;
        printf("\nOpponent's Chickens: \n");
        displayChickAttributes(opponentChickenArsenal);

            do {
                printf("\nChoose your target (1 - 3): ");
                scanf("%d",&enemyChoice);
            } while (isChickenAlive(opponentChickenArsenal[enemyChoice-1]) || enemyChoice > 3 || enemyChoice < 1 );

            printf("\nYour Chickens: \n");
            displayChickAttributes(playerChickenArsenal);

            do {
                printf("Choose your chicken (1 - 3): ");
                scanf("%d",&chickChoice);
            } while (isChickenAlive(playerChickenArsenal[chickChoice-1]) || chickChoice > 3 || chickChoice < 1);
            displayChickenInfo(playerChickenArsenal[chickChoice-1]);
                
            while (1){
                printf("Choose your move (1 - 3): ");
                scanf("%d", &skillChoice);
                if (isEnergyEnough(playerChickenArsenal[chickChoice-1], skillChoice) && skillChoice < 4 && skillChoice > 0){
                    newEnergy = isEnergyEnough(playerChickenArsenal[chickChoice-1], skillChoice);
                    break;
                };
            };
        system("clear");
        // UPDATE
        attack(client_sock, playerChickenArsenal, opponentChickenArsenal, skillChoice, chickChoice-1, enemyChoice-1);

};

void catAtkMove(char * buffer, char * name, char * move, char * enemy, int damage){
    char str[4];
    //convert int to string
        sprintf(str, "%d", damage);
    printf("\n%s used %s to attack %s -%d HP", name, move, enemy, damage);
    strcat(buffer, name);
    strcat(buffer, " used ");
    strcat(buffer, move);
    strcat(buffer, " to attack ");
    strcat(buffer, enemy);
    strcat(buffer, " -");
    strcat(buffer, str);
    strcat(buffer, " HP");
}

void catSpecialMove(char * buffer, char * name, char * move){
    strcat(buffer, name);
    strcat(buffer, " used ");
    strcat(buffer, move);
}

void catDefMove(char * buffer, char * name, char * move){
    printf("\n%s defended their self using %s\n", name, move); 
    strcat(buffer, name);
    strcat(buffer, " successfully defended using ");
    strcat(buffer, move);

}

void scratch()
{
    printf(" \n +=========================+ \n");
    printf(" |         SCRATCH         | \n");
    printf(" +=========================+ \n");
    printf(" ⠀⠀⠀⠀⠙⢦⡀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀\n");
    printf("⠀ ⠀⠈⠳⣄⠀⠈⠑⢦⡤⠔⠒⠒⢶⣦⣄⠀⠀ ⠀ \n");
    printf("⠀ ⠀⠀⠀⠀⠈⠳⣤⣀⠀⠀⣤⣞⣉⠁⠀⠀⠀ ⠀⠀\n");
    printf("⠀ ⠀⠀⠀⠀⠀⠀⠀⢳⡀⠀⣤⣄⣀⣩⣽⠿⠀ ⠀⠀\n");
    printf("⠀⠀ ⠀⠀⠀⠀⠀⠀⠀⢹⣤⢀⣙⣦⣀⣠⠀⠀⠀⠀\n");
    printf("⠀⠀⠀ ⠀⠀⠀⠀⠀⠀⠀⠀⠉⠉⠉⠉⠉⠀⠀⠀⠀\n");
    sleep(0.8);
}

void scratchSend(char * buffer)
{
    char move[] = "\n +=========================+ \n |         SCRATCH         | \n +=========================+ \n ⠀⠀⠀⠀⠙⢦⡀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀\n⠀ ⠀⠈⠳⣄⠀⠈⠑⢦⡤⠔⠒⠒⢶⣦⣄⠀⠀ ⠀ \n⠀ ⠀⠀⠀⠀⠈⠳⣤⣀⠀⠀⣤⣞⣉⠁⠀⠀⠀ ⠀⠀\n⠀ ⠀⠀⠀⠀⠀⠀⠀⢳⡀⠀⣤⣄⣀⣩⣽⠿⠀ ⠀⠀\n⠀⠀ ⠀⠀⠀⠀⠀⠀⠀⢹⣤⢀⣙⣦⣀⣠⠀⠀⠀⠀\n⠀⠀⠀ ⠀⠀⠀⠀⠀⠀⠀⠀⠉⠉⠉⠉⠉⠀⠀⠀⠀\n";
    strcat(buffer, move);

}

void tariStrike()
{
    printf("\n+=========================+    \n");
    printf("|       TARI STRIKE       |     \n");
    printf("+=========================+     \n");
    printf("⠀ ⠀⠀⠀⠙⢦⡀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀  ⠀⠀⠀⠀\n");
    printf("⠀ ⠀⠈⠳⣄⠀⠈⠑⢦⡤⠔⠒⠒⢶⣦⣄⠀⠀⠀ ⠀⠀⠀\n");
    printf(" ⠀⠀⠀⢠⣿⣾⡷⣤⣀⠀⠀⣤⣞⣉⠁⠀⠀⠀⠀ ⠀⠀⠀\n");
    printf(" ⢴⣶⢿⣻⡿⠋⠀⠀⢳⡀⠀⣤⣄⣀⣩⣽⠿⠀⠀ ⠀⠀⠀\n");
    printf("⠀  ⠀⠀⠀⠀⠀⠀⠀⠀⢹⣤⢀⣙⣦⣀⣠⠀⠀⠀⠀⠀⠀\n");
    printf("⠀⠀  ⠀⠀⠀⠀⠀⠀⠀⠀⠀⠉⠉⠉⠉⠉⠀⠀⠀⠀⠀⠀\n");
    sleep(0.8);
}

void tariStrikeSend(char * buffer){
    char move[] = " \n+=========================+    \n |       TARI STRIKE       |     \n +=========================+     \n⠀ ⠀⠀⠀⠙⢦⡀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀  ⠀⠀⠀⠀\n⠀ ⠀⠈⠳⣄⠀⠈⠑⢦⡤⠔⠒⠒⢶⣦⣄⠀⠀⠀ ⠀⠀⠀\n ⠀⠀⠀⢠⣿⣾⡷⣤⣀⠀⠀⣤⣞⣉⠁⠀⠀⠀⠀ ⠀⠀⠀\n ⢴⣶⢿⣻⡿⠋⠀⠀⢳⡀⠀⣤⣄⣀⣩⣽⠿⠀⠀ ⠀⠀⠀\n⠀  ⠀⠀⠀⠀⠀⠀⠀⠀⢹⣤⢀⣙⣦⣀⣠⠀⠀⠀⠀⠀⠀\n⠀⠀  ⠀⠀⠀⠀⠀⠀⠀⠀⠀⠉⠉⠉⠉⠉⠀⠀⠀⠀⠀⠀\n";
    strcat(buffer, move);
}

void holyShield()
{
    printf(" \n+=========================+     \n");
    printf("|        HOLY SHIELD      |     \n");
    printf("+=========================+     \n");
    printf("⠀⠀ ⢀⣀⣀⠀⠀⠀⠀⠀⠀⠀⣀⣀⡀⠀⠀⠀⠀⠀⠀\n");
    printf("⠀⠀ ⢸⡏⠉⠛⠿⠿⣿⠿⠿⠛⠛⢹⡇⠀⠀⠀⠀\n");
    printf("⠀⠀ ⢸⡇⠀⠀ ⠀⢸⡇⠀⠀ ⢸⡇⠀ ⠀⠀⠀⠀\n");
    printf("⠀⠀ ⢸⡟⠛⠛⠛⠛⣿⠛⠛⠛⠛⣿⡇⠀ ⠀⠀⠀⠀\n");
    printf("⠀⠀  ⣿⣆⠀⠀ ⢸⡇⠀⠀ ⣠⡿⠀⠀⠀⠀⠀⠀\n");
    printf("⠀⠀   ⠙⠻⢶⣾⣽⣤⣶⠾⠟⠁⠀⠀ ⠀⠀⠀\n");
    sleep(0.8);
}

void holyShieldSend(char * buffer){
    char move[] = " \n+=========================+     \n |        HOLY SHIELD      |     \n +=========================+     \n⠀⠀ ⢀⣀⣀⠀⠀⠀⠀⠀⠀⠀⣀⣀⡀⠀⠀⠀⠀⠀⠀\n⠀⠀ ⢸⡏⠉⠛⠿⠿⣿⠿⠿⠛⠛⢹⡇⠀⠀⠀⠀\n⠀⠀ ⢸⡇⠀⠀⠀⠀⢸⡇⠀⠀⠀ ⢸⡇⠀ ⠀⠀⠀⠀\n⠀⠀ ⢸⡟⠛⠛⠛⠛⣿⠛⠛⠛⠛⣿⡇⠀ ⠀⠀⠀⠀\n⠀⠀  ⣿⣆⠀⠀⠀⢸⡇⠀⠀⠀ ⣠⡿⠀⠀⠀⠀⠀⠀\n⠀⠀   ⠙⠻ ⢶ ⣾⣽⣤⣶⠾⠟⠁⠀⠀ ⠀⠀⠀\n";
    strcat(buffer, move);
}

void featherShield()
{
    printf("\n+=========================+     \n");
    printf("|      FEATHER SHIELD     |     \n");
    printf("+=========================+     \n");
    printf("⠀ ⢰⠒⠲⡄⢀⣀⣀⠀⠀⠀⠀⠀⠀⠀⠀⣀⣀⡀⣀⣀⣀⠀⠀⠀⠀⠀\n");
    printf("⠀ ⣞⡁⠀⠈⢻⡏⠉⠛⠿⠿⣿⠿⠿⠛⠛⢹⡏⠁⠀⠀⢹⠀  ⠀⠀⠀\n");
    printf(" ⠀⣇⡤⠀⠀⢸⡇⠀⠀⠀⠀⢸⡇⠀⠀⠀⢸⡇⠀⠀ ⠒⢯⡀   ⠀⠀⠀\n");
    printf("⠀ ⢮⣠⠀⠀⢸⡟⠛⠛⠛⠛⣿⠛⠛⠛⠛⣿⡇⠀⠀⢷⠒⠃  ⠀⠀⠀\n");
    printf("⠀ ⡰⠁⡄⠀⠀⣿⣆⠀⠀⠀⢸⡇⠀⠀⠀⣠⡿⠀⠀⣧⠼⠀  ⠀⠀⠀\n");
    printf("⠀ ⠉⠹⣅⣀⡼⠁⠙⠻⢶⣾⣽⣤⣶⠾⠟⠳⠤⠤⠚⠀⠀    ⠀⠀\n");
    sleep(0.8);
}

void featherShieldSend(char * buffer){
    char move[] = "   \n+=========================+     \n   |      FEATHER SHIELD     |     \n   +=========================+     \n⠀ ⢰⠒⠲⡄⢀⣀⣀⠀⠀⠀⠀⠀⠀⠀⠀⣀⣀⡀⣀⣀⣀⠀⠀⠀⠀⠀\n⠀ ⣞⡁⠀⠈⢻⡏⠉⠛⠿⠿⣿⠿⠿⠛⠛⢹⡏⠁⠀⠀⢹⠀  ⠀⠀⠀\n ⠀⣇⡤⠀⠀⢸⡇⠀⠀⠀⠀⢸⡇⠀⠀⠀⢸⡇⠀⠀ ⠒⢯⡀   ⠀⠀⠀\n⠀ ⢮⣠⠀⠀⢸⡟⠛⠛⠛⠛⣿⠛⠛⠛⠛⣿⡇⠀⠀⢷⠒⠃  ⠀⠀⠀\n⠀ ⡰⠁⡄⠀⠀⣿⣆⠀⠀⠀⢸⡇⠀⠀⠀⣠⡿⠀⠀⣧⠼⠀  ⠀⠀⠀\n⠀ ⠉⠹⣅⣀⡼⠁⠙⠻⢶⣾⣽⣤⣶⠾⠟⠳⠤⠤⠚⠀⠀    ⠀⠀\n";
    strcat(buffer, move);
}

void flyingDefense()
{
    printf("\n+=========================+     \n");
    printf("|      FLYING DEFENSE     |     \n");
    printf("+=========================+     \n");
    printf("⠀⠀⠀⠀⡟⠛⠛⠛⠻⣿⣿⣿⣿⣿⣿⣿⠟⠛⠛⠛⡇⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⡇⠀⠀⡏⠓⠦⢀⠤⠤⠤⡀⠞⠉⣹⠀⠀⢸⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⡇⠀⢠⠞⠓⠀⠘⠤⠤⠤⠃⠀⠉⠉⢳⠀⢸⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⡇⠀⠈⡟⠁⠀⠀⠀⠀⠀⠀⠀⠀⠙⡏⠉ ⡇⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⢳⡀⠀⠈⣟⠁⡰⠀⠀⠀⢤⣘⠷⠃⠀ ⡠⠃⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠀⠘⣆⣀⣀⣀⣀⣀⣀⣀⣀⣀⣀⣀⡔⠃⠀⠀⠀⠀⠀⠀\n");
    sleep(0.8);
}

void flyingDefenseSend(char * buffer){
    char move[] = "   \n +=========================+     \n |      FLYING DEFENSE     |     \n +=========================+     \n⠀⠀⠀⠀⡟⠛⠛⠛⠻⣿⣿⣿⣿⣿⣿⣿⠟⠛⠛⠛⡇⠀⠀⠀⠀⠀\n⠀⠀⠀⠀⡇⠀⠀⡏⠓⠦⢀⠤⠤⠤⡀⠞⠉⣹⠀⠀⢸⠀⠀⠀⠀⠀\n⠀⠀⠀⠀⡇⠀⢠⠞⠓⠀⠘⠤⠤⠤⠃⠀⠉⠉⢳⠀⢸⠀⠀⠀⠀\n⠀⠀⠀⠀⡇⠀⠈⡟⠁⠀⠀⠀⠀⠀⠀⠀⠀⠙⡏⠉ ⡇⠀⠀⠀⠀\n⠀⠀⠀⠀⢳⡀⠀⠈⣟⠁⡰⠀⠀⠀⢤⣘⠷⠃⠀ ⡠⠃⠀⠀⠀\n⠀⠀⠀⠀⠀⠘⣆⣀⣀⣀⣀⣀⣀⣀⣀⣀⣀⣀⡔⠃⠀⠀⠀⠀⠀⠀\n";
    strcat(buffer, move);
}

void blindingRGB()
{
    printf("\n +====================================+     \n");
    printf(" |        BLINDING RGB FEATHERS       |     \n");
    printf(" +====================================+     \n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⣀⣀⠀⢸⣿⡇⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⣠⠞⠁⢀⣠⠖⠀⣠⢠⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠈⠀⣀⡴⠃⠀⠀⢀⡟⠀⡇⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠴⠋⠀⠀⡿⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀\n");
    printf(" ⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⡖⠉⣭⡕⣄⡀⠀⠀⠀⠀⢠⠇⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⣀⡤⠤⠧⠤⠤⠤⡏⠁⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⡇⢠⣾⣯⣿⡆⠀⡼⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠈⠓⠒⡖⠒⢲⠋⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠙⠁⠈⠋⠀⠀⠀⠀⠀⠀⠀⠀⠀            ⠀\n");
    sleep(0.8);
}

void blindingRGBSend(char * buffer){
    char move[] = "\n +====================================+     \n |        BLINDING RGB FEATHERS       |     \n +====================================+     \n⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⣀⣀⠀⢸⣿⡇⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀\n⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⣠⠞⠁⢀⣠⠖⠀⣠⢠⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀\n⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠈⠀⣀⡴⠃⠀⠀⢀⡟⠀⡇⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀\n⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠴⠋⠀⠀⡿⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀\n ⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⡖⠉⣭⡕⣄⡀⠀⠀⠀⠀⢠⠇⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀\n⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⡇⢠⣾⣯⣿⡆⠀⡼⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀\n⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⡇⢠⣾⣯⣿⡆⠀⡼⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀\n⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠈⠓⠒⡖⠒⢲⠋⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀\n⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠙⠁⠈⠋⠀⠀⠀⠀⠀⠀⠀⠀⠀            ⠀\n";
    strcat(buffer, move);
}

void ultimateStpeter()
{
    printf("\n+=========================+     \n");
    printf("| HEALING FOR EVERYTHING  |     \n");
    printf("+=========================+     \n");
    printf("⠀ ⠀  ⠀⠀⣶⡆⠀⠀⠀⠀⠀⠀⠀⠀⣀⣶⣆⡀⠀⠀⠀⠀⠀⠀\n");
    printf("⠀ ⠀⠀⣶⣶⣿⣷⣶⠀⠀⢰⡆⠀⠀⠘⢻⣿⡟⠃⠀⠀⠀⠀⠀\n");
    printf(" ⠀⠀⠀⠀⠀⣿⡇⠀⠀⠘⠛⣿⠛⠀⠀⠀⠉⠉⠀⠀⠀⠀⠀⠀\n");
    printf("⠀ ⠀⠀⠀⠀⠀⠀⠀⢠⣤⠀⠈⠀⠀⠀⠀⢠⡄⠀⠀⠀⠀⠀ \n");
    printf("⠀ ⠀⣤⠀⠀⠀⠀⣶⣾⣿⣶⠀⠀⠀⣶⣶⣷⣶⡆⠀⠀⠀⠀⠀\n");
    printf("⠀ ⠛⣿⠛⠀⠀⠀⠀⠸⠿⠀⠀⠀⠀⠀⠀⠿⠀⠀⠀⠀⠀⠀\n");
    sleep(0.8);
}

void ultimateStpeterSend(char * buffer){
    char move[] = " \n+=========================+     \n | HEALING FOR EVERYTHING  |     \n +=========================+     \n⠀ ⠀  ⠀⠀⣶⡆⠀⠀⠀⠀⠀⠀⠀⠀⣀⣶⣆⡀⠀⠀⠀⠀⠀⠀\n⠀ ⠀⠀⣶⣶⣿⣷⣶⠀⠀⢰⡆⠀⠀⠘⢻⣿⡟⠃⠀⠀⠀⠀⠀\n ⠀⠀⠀⠀⠀⣿⡇⠀⠀⠘⠛⣿⠛⠀⠀⠀⠉⠉⠀⠀⠀⠀⠀⠀\n⠀ ⠀⠀⠀⠀⠀⠀⠀⢠⣤⠀⠈⠀⠀⠀⠀⢠⡄⠀⠀⠀⠀⠀ \n⠀ ⠀⣤⠀⠀⠀⠀⣶⣾⣿⣶⠀⠀⠀⣶⣶⣷⣶⡆⠀⠀⠀⠀⠀\n⠀ ⠛⣿⠛⠀⠀⠀⠀⠸⠿⠀⠀⠀⠀⠀⠀⠿⠀⠀⠀⠀⠀⠀\n";
    strcat(buffer, move);
}

void ultimatePabo()
{
    printf("    \n+=========================+     \n");
    printf("    |        TIKTILAOK        |     \n");
    printf("    +=========================+     \n");
    printf("⠀⠀ ⠀⠈⠛⠛⣛⣿⣿⣿⣿⣿⣚⣫⠋⠀⠀⠀⠀⠀⠀⠀⢀⡀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀ ⠀⠀⠀⢉⡷⠊⠁⣀⡀⠀⢳⡀⠀⠀⠀⠀⣠⠾⠉⠀⠀⠀⠀ ⠀\n");
    printf("⠀⠀⠀⠀⠀⠀⢸⠁⠀⠀⠀⠘⠛⠀⠀⠀⣨⠽⠛⠀⣉⣀⣀⣀⡀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠀⠀⢾⠀⠀⠀⠀⠀⠀⠀⠀⠀⢈⡽⠛⠃⢨⣍⠉⠉⠉⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠀⠀⢸⠀⠀⠀⠀⠀⠀⠀⠀⠀⠸⡄⠀⠀⠀⠀⠉⠳⣄⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠳⢤⣀⣄⣀⣀⣀⣀⣤⡇⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀\n");
    sleep(0.8);
}

void ultimatePaboSend(char * buffer){
    char move[] = "    \n+=========================+     \n    |        TIKTILAOK        |     \n    +=========================+     \n⠀⠀ ⠀⠈⠛⠛⣛⣿⣿⣿⣿⣿⣚⣫⠋⠀⠀⠀⠀⠀⠀⠀⢀⡀⠀⠀⠀⠀\n⠀⠀⠀ ⠀⠀⠀⢉⡷⠊⠁⣀⡀⠀⢳⡀⠀⠀⠀⠀⣠⠾⠉⠀⠀⠀⠀ ⠀\n⠀⠀⠀⠀⠀⠀⢸⠁⠀⠀⠀⠘⠛⠀⠀⠀⣨⠽⠛⠀⣉⣀⣀⣀⡀⠀⠀⠀⠀\n⠀⠀⠀⠀⠀⠀⢾⠀⠀⠀⠀⠀⠀⠀⠀⠀⢈⡽⠛⠃⢨⣍⠉⠉⠉⠀⠀⠀⠀\n⠀⠀⠀⠀⠀⠀⢸⠀⠀⠀⠀⠀⠀⠀⠀⠀⠸⡄⠀⠀⠀⠀⠉⠳⣄⠀⠀⠀⠀\n⠀⠀⠀⠀⠀⠀⠀⠳⢤⣀⣄⣀⣀⣀⣀⣤⡇⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀\n";
    strcat(buffer, move);
}

void ultimatePato()
{
    printf("\n +====================================+     \n");
    printf(" |            TWISTER ATTACK          |     \n");
    printf(" +====================================+     \n");
    printf(" ⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢈⣉⠵⠃⠀⠀⠀⠰⢽⡇⠀⠀⣴⡊⢩⠆⠀⠀\n");
    printf(" ⢀⡤⠤⠤⢤⣄⠀⠀⠀⠒⠏⠉⠁⠦⠤⣄⣠⠔⣒⣋⡉⠀⠀⠀⢀⡤⠞⠀  ⠀\n");
    printf(" ⠯⠀⠀⣶⡆⠀⠾⡤⡄⠤⠤⡤⠤⠤⠤⣄⠀⠀⠀⠀⠀⠀⠈⠉⠉⠁⠀⠀⠀⠀⠀\n");
    printf(" ⠀⠀⠀⠀⠀⠀⠸⡗⠛⠠⠔⠒⠦⣄⠀⠈⠉⠉⠓⠒⠒⠒⠊⠓⠒⠀⠀⠀⠀⠀⠀\n");
    printf(" ⣀⣀⣀⣀⣀⣤⠇⠀⠀⠀⠀⣠⠤⡄⢸⠈⠉⠉⠒⠒⠤⠤⣖⠒⠒⠒⠲⣄   \n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠉⠑⠚⠉⠀⠀⠀⠀⠶⣖⣋⣁⣠⠃⠰⣖⠂⠀  ⠀\n");
    sleep(0.8);
}

void ultimatePatoSend(char * buffer){
    char move[] = "\n +====================================+     \n |            TWISTER ATTACK          |     \n +====================================+     \n ⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢈⣉⠵⠃⠀⠀⠀⠰⢽⡇⠀⠀⣴⡊⢩⠆⠀⠀\n ⢀⡤⠤⠤⢤⣄⠀⠀⠀⠒⠏⠉⠁⠦⠤⣄⣠⠔⣒⣋⡉⠀⠀⠀⢀⡤⠞⠀  ⠀\n ⠯⠀⠀⣶⡆⠀⠾⡤⡄⠤⠤⡤⠤⠤⠤⣄⠀⠀⠀⠀⠀⠀⠈⠉⠉⠁⠀⠀⠀⠀⠀\n ⠀⠀⠀⠀⠀⠀⠸⡗⠛⠠⠔⠒⠦⣄⠀⠈⠉⠉⠓⠒⠒⠒⠊⠓⠒⠀⠀⠀⠀⠀⠀\n ⣀⣀⣀⣀⣀⣤⠇⠀⠀⠀⠀⣠⠤⡄⢸⠈⠉⠉⠒⠒⠤⠤⣖⠒⠒⠒⠲⣄   \n⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠉⠑⠚⠉⠀⠀⠀⠀⠶⣖⣋⣁⣠⠃⠰⣖⠂⠀  ⠀\n";
    strcat(buffer, move);
}

void ultimateBroiler()
{
    printf(" \n+====================================+     \n");
    printf(" |  ADIDAS GIGANTIFICATION: SCRACTCH  |     \n");
    printf(" +====================================+     \n");
    printf("   ⠒⣶⣲⣶⣶⣖⠒⠒⠒⠒⠒⠒⠒⠒⠒⣒⣐⣒⣒⣲⣖⠒⠒⠒⠀⠀⠀⠀⠀⠀\n");
    printf("   ⠀⢻⣻⣿⣿⣿⣿⢦⡀⠈⠓⠒⠂⣠⢼⣯⣿⣿⣟⣻⠿⠿⡇⠀⠀⠀⠀⠀⠀⠀⠀\n");
    printf("   ⠈⢹⡈⠟⣟⢿⣟⢿⣝⣦⡀⠠⣿⣿⣿⣋⠁⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀\n");
    printf("   ⠀⢀⠉⠃⠀⠛⢿⡮⣿⣷⡼⢿⣿⣹⣿⣤⣶⣶⣶⣤⣄⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀\n");
    printf("   ⠀⠈⠓⠒⡆⠀⣄⡈⣿⣿⣦⣿⡟⣿⣽⠿⠿⠿⠿⠿⢿⡇⠀⠀⠀⠀⠀⠀⠀⠀⠀\n");
    printf("   ⠀⣇⠀⠀⣇⠀⠀⢸⡀⠉⠪⣷⣿⣿⣿⣵⣄⡀⠀⠀⠀⠋⠀⠀⠀⠀⠀⠀⠀⠀⠀\n");
    printf("   ⠀⠀⢇⠀⠈⢦⡀⠀⠑⠢⠄⠀⠈⠻⣝⣻⣿⣷⣿⠶⠂⠀⠀⠀⠀⠀⠀⠀\n");
    printf("     ⣀⣀⣀⣀⣨⣍⣉⣁⣀⣘⣁⣖⣋⣀⣀⣀⣀⣀⣀⣀⣉⣋⣳⣴⣂⠀⠀⠀⠀⠀⠀\n");
    sleep(0.8);
}

void ultimateBroilerSend(char * buffer){
    char move[] = " \n+====================================+     \n |  ADIDAS GIGANTIFICATION: SCRACTCH  |     \n +====================================+     \n   ⠒⣶⣲⣶⣶⣖⠒⠒⠒⠒⠒⠒⠒⠒⠒⣒⣐⣒⣒⣲⣖⠒⠒⠒⠀⠀⠀⠀⠀⠀\n   ⠀⢻⣻⣿⣿⣿⣿⢦⡀⠈⠓⠒⠂⣠⢼⣯⣿⣿⣟⣻⠿⠿⡇⠀⠀⠀⠀⠀⠀⠀⠀\n   ⠈⢹⡈⠟⣟⢿⣟⢿⣝⣦⡀⠠⣿⣿⣿⣋⠁⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀\n   ⠀⢀⠉⠃⠀⠛⢿⡮⣿⣷⡼⢿⣿⣹⣿⣤⣶⣶⣶⣤⣄⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀\n   ⠀⠈⠓⠒⡆⠀⣄⡈⣿⣿⣦⣿⡟⣿⣽⠿⠿⠿⠿⠿⢿⡇⠀⠀⠀⠀⠀⠀⠀⠀⠀\n   ⠀⣇⠀⠀⣇⠀⠀⢸⡀⠉⠪⣷⣿⣿⣿⣵⣄⡀⠀⠀⠀⠋⠀⠀⠀⠀⠀⠀⠀⠀⠀\n   ⠀⠀⢇⠀⠈⢦⡀⠀⠑⠢⠄⠀⠈⠻⣝⣻⣿⣷⣿⠶⠂⠀⠀⠀⠀⠀⠀⠀\n     ⣀⣀⣀⣀⣨⣍⣉⣁⣀⣘⣁⣖⣋⣀⣀⣀⣀⣀⣀⣀⣉⣋⣳⣴⣂⠀⠀⠀⠀⠀⠀\n";
    strcat(buffer, move);
}

void ultimateRGB()
{
    printf("  \n +=========================+     \n");
    printf(" |       NUCLEAR FEATHER     |     \n");
    printf(" +=========================+     \n");
    printf("⠀⠀⠀⠀⠀⠀⠀⠀⣴⠾⠟⠋⠉⠛⠛⠛⠫⢿⣶⡄⠀⠀⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠀⠀⡞⡀⠀⣄⠀⠧⢸⠀⠀⣆⠀⠀⠸⡅⠀⠀⠀⠀⠀⠀ \n");
    printf("⠀⠀⠀⠀⠀⠀⡇⠈⠣⡜⣆⠀⡇⠀⢳⠀⢨⠃⠀⡼⠀⠀⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠀⠀⠘⠦⢤⠀⠈⣾⠀⢰⠃⡸⢁⡴⠋⣀⡤⢤⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠘⠉⠙⠲⣜⡇⢸⠈⢸⠁⠈⡞⠁⢠⠧⠤⠄⠀⠀⠀⠀⠀\n");
    printf("⠀⠀⠀⠀⠘⠉⠩⠭⢤⡁⡇⢸⡄⠸⡀⢰⡇⢠⠥⢤⡀⠀⠀⠀⠀⠀⠀\n");
    sleep(0.8);
}

void ultimateRGBSend(char * buffer){
    char move[] = "  \n +=========================+     \n |       NUCLEAR FEATHER     |     \n +=========================+     \n⠀⠀⠀⠀⠀⠀⠀⠀⣴⠾⠟⠋⠉⠛⠛⠛⠫⢿⣶⡄⠀⠀⠀⠀⠀⠀⠀\n⠀⠀⠀⠀⠀⠀⡞⡀⠀⣄⠀⠧⢸⠀⠀⣆⠀⠀⠸⡅⠀⠀⠀⠀⠀⠀ \n⠀⠀⠀⠀⠀⠀⠀⡇⠈⠣⡜⣆⠀⡇⠀⢳⠀⢨⠃⠀⡼⠀⠀⠀⠀⠀⠀⠀\n⠀⠀⠀⠀⠀⠀⠀⠘⠦⢤⠀⠈⣾⠀⢰⠃⡸⢁⡴⠋⣀⡤⢤⠀⠀⠀⠀\n⠀⠀⠀⠀⠀⠘⠉⠙⠲⣜⡇⢸⠈⢸⠁⠈⡞⠁⢠⠧⠤⠄⠀⠀⠀⠀⠀\n⠀⠀⠀⠀⠘⠉⠩⠭⢤⡁⡇⢸⡄⠸⡀⢰⡇⢠⠥⢤⡀⠀⠀⠀⠀⠀⠀\n";
    strcat(buffer, move);
}

void ultimateGoldenchicken()
{
    printf("\n +====================================+     \n");
    printf(" |      ART OF DERBY: TARI SLASH      |     \n");
    printf(" +====================================+     \n");
    printf("  ⠒⣶⣲⣶⣶⣖⠒⠒⠒⠒⠒⠒⠒⠒⠒⣒⣐⣒⣒⣲⣖⠒⠒⠒⠀⠀⠀⠀⠀⠀\n");
    printf("  ⠀⢻⣻⣿⣿⣿⣿⢦⡀⠈⠊⠉⠃⣠⢼⣯⣿⣿⣟⣻⠿⠿⡇⠀ ⠀⠀⠀⠀⠀⠀\n");
    printf("  ⠀⠦⡈⠟⣟⢿⣟⢿⣝⣦⡀⠠⣿⣿⣿⣋⠁⠀⠀⠦⣤⠤⣄⠀⠀⠀⠀⠀⠀⠀\n");
    printf("  ⠀⠀⢧⠀⢸⢻⣿⡮⣿⣷⣼⣿⣿⣹⣿⣤⣶⣶⣶⣤⣄⠀⠘⡆⠀⠀⠀⠀⠀⠀\n");
    printf("  ⢠⠰⠼⠀⣸⣯⣿⣿⣿⣿⣿⣿⣿⣿⣽⠿⠿⠿⠿⠿⢿⡇⠀⠀⠀⠀⠀⠀⠀⠀\n");
    printf("  ⠘⠂⢀⣼⣿⣿⣿⣿⠀⠉⠪⣷⣿⣿⣿⣵⣄⡀⠀⠀⠀⠋⠀⣠ ⠀⠀⠀⠀⠀⠀\n");
    printf("  ⠀⠻⠿⠿⠿⠿⠋⣀⣀⢠⢤⠀⠈⢻⣿⣿⣿⣷⣿⠶⠂⠀⣧⠀ ⠀⠀⠀⠀⠀⠀\n");
    printf("  ⣀⣐⣒⣒⣲⣄⣉⣁⣈⣁⣀⣘⣶⣀⣉⣉⣁⣀⣘⣚⣓⣉⣀⣀⣀⠀⠀⠀⠀⠀⠀\n");
    sleep(0.8);
}

void ultimateGoldenchickenSend(char * buffer){

    char move[] = "\n +====================================+     \n |      ART OF DERBY: TARI SLASH      |     \n +====================================+     \n  ⠒⣶⣲⣶⣶⣖⠒⠒⠒⠒⠒⠒⠒⠒⠒⣒⣐⣒⣒⣲⣖⠒⠒⠒⠀⠀⠀⠀⠀⠀\n  ⠀⢻⣻⣿⣿⣿⣿⢦⡀⠈⠊⠉⠃⣠⢼⣯⣿⣿⣟⣻⠿⠿⡇⠀ ⠀⠀⠀⠀⠀⠀\n  ⠀⠦⡈⠟⣟⢿⣟⢿⣝⣦⡀⠠⣿⣿⣿⣋⠁⠀⠀⠦⣤⠤⣄⠀⠀⠀⠀⠀⠀⠀\n  ⠀⠀⢧⠀⢸⢻⣿⡮⣿⣷⣼⣿⣿⣹⣿⣤⣶⣶⣶⣤⣄⠀⠘⡆⠀⠀⠀⠀⠀⠀\n  ⢠⠰⠼⠀⣸⣯⣿⣿⣿⣿⣿⣿⣿⣿⣽⠿⠿⠿⠿⠿⢿⡇⠀⠀⠀⠀⠀⠀⠀⠀\n  ⠘⠂⢀⣼⣿⣿⣿⣿⠀⠉⠪⣷⣿⣿⣿⣵⣄⡀⠀⠀⠀⠋⠀⣠ ⠀⠀⠀⠀⠀⠀\n  ⠀⠻⠿⠿⠿⠿⠋⣀⣀⢠⢤⠀⠈⢻⣿⣿⣿⣷⣿⠶⠂⠀⣧⠀ ⠀⠀⠀⠀⠀⠀\n  ⣀⣐⣒⣒⣲⣄⣉⣁⣈⣁⣀⣘⣶⣀⣉⣉⣁⣀⣘⣚⣓⣉⣀⣀⣀⠀⠀⠀⠀⠀⠀\n";
    strcat(buffer, move);
}

void ultimateTalisayin()
{
    printf(" \n+===========================================+    \n");
    printf(" |   RAGE ART OF DERBY: MULTIPLE TARI SLASH  |    \n");
    printf(" +===========================================+    \n");
    printf("     ⠒⣶⣲⣶⣶⣖⠒⠒⠒⠒⠒⠒⠒⠒⠒⣒⣐⣒⣒⣲⣖⠒⠒⠒⠀⠀⠀⠀⠀⠀\n");
    printf("     ⠀⠀⠈⠻⣿⣿⣿⢦⡉⠓⠊⠓⠋⣠⢼⣯⣿⣿⣟⣻⠿⠿⡇⠀⠀⠀⠀⠀⠀⠀\n");
    printf("     ⣰⡇⠀⢀⣨⠙⢿⣿⣝⣦⡀⠠⣿⣿⣿⣋⠁⠀⠀⠤⠶⢤⡴⠦⠀⠀⠀⠀⠀⠀\n");
    printf("     ⢽⣿⣿⡿⠛⠁⠀⠈⡿⣷⣼⣿⣿⣹⣿⣤⣶⣶⣶⣤⣄⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀\n");
    printf("     ⠀⠀⠀⢠⣀⣠⣴⣯⣷⡲⠻⣿⣿⣿⣽⠿⠿⠿⠿⠿⢿⡇⠀⠀⠀⠀⠀⠀⠀⠀⠀\n");
    printf("     ⣤⣴⡆⠘⠛⠿⠟⠋⣡⣀⠀⠈⠻⡿⣿⣵⣄⡀⠀⠀⠀⢋⣄⢠⠤⠀⠀⠀⠀⠀⠀\n");
    printf("     ⠿⠿⠁⠲⣶⣒⣲⣾⣿⠃⢸⠀⢰⠂⠙⠿⣟⣳⣿⡶⠂⠀⠈⠁⠀⠀⠀⠀⠀⠀⠀\n");
    printf("     ⣀⣀⣀⣀⣨⣍⣉⣁⣀⣘⣁⣖⣋⣀⣀⣀⣀⣀⣀⣀⣉⣋⣳⣴⣂⠀⠀⠀⠀⠀⠀\n");
    sleep(0.8);
}

void ultimateTalisayinSend(char * buffer){

    char move[] = " \n+===========================================+    \n |   RAGE ART OF DERBY: MULTIPLE TARI SLASH  |    \n +===========================================+    \n     ⠒⣶⣲⣶⣶⣖⠒⠒⠒⠒⠒⠒⠒⠒⠒⣒⣐⣒⣒⣲⣖⠒⠒⠒⠀⠀⠀⠀⠀⠀\n     ⠀⠀⠈⠻⣿⣿⣿⢦⡉⠓⠊⠓⠋⣠⢼⣯⣿⣿⣟⣻⠿⠿⡇⠀⠀⠀⠀⠀⠀⠀\n     ⣰⡇⠀⢀⣨⠙⢿⣿⣝⣦⡀⠠⣿⣿⣿⣋⠁⠀⠀⠤⠶⢤⡴⠦⠀⠀⠀⠀⠀⠀\n     ⢽⣿⣿⡿⠛⠁⠀⠈⡿⣷⣼⣿⣿⣹⣿⣤⣶⣶⣶⣤⣄⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀\n     ⠀⠀⠀⢠⣀⣠⣴⣯⣷⡲⠻⣿⣿⣿⣽⠿⠿⠿⠿⠿⢿⡇⠀⠀⠀⠀⠀⠀⠀⠀⠀\n     ⣤⣴⡆⠘⠛⠿⠟⠋⣡⣀⠀⠈⠻⡿⣿⣵⣄⡀⠀⠀⠀⢋⣄⢠⠤⠀⠀⠀⠀⠀⠀\n     ⠿⠿⠁⠲⣶⣒⣲⣾⣿⠃⢸⠀⢰⠂⠙⠿⣟⣳⣿⡶⠂⠀⠈⠁⠀⠀⠀⠀⠀⠀⠀\n     ⣀⣀⣀⣀⣨⣍⣉⣁⣀⣘⣁⣖⣋⣀⣀⣀⣀⣀⣀⣀⣉⣋⣳⣴⣂⠀⠀⠀⠀⠀⠀\n";
    strcat(buffer, move);
}
