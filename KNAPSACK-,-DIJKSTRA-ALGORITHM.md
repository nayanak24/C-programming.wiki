dijkstra's algorithm

#include <stdio.h>

#include <stdbool.h>

#include <limits.h>

#define SIZE 6

// Function to find the vertex with the minimum distance value, from the set of vertices not yet included in the shortest path tree

int minDistance(int dist[], bool visited[]) {

int min = INT_MAX, minIndex;


for (int v = 0; v < SIZE; v++) {

    if (visited[v] == false && dist[v] <= min) {

        min = dist[v];

        minIndex = v;

    }

}


return minIndex;
}

// Function to print the shortest path from source to destination

void printPath(int parent[], int j) {

if (parent[j] == -1)

    return;

printPath(parent, parent[j]);

printf("%d ", j);
}

// Function to print the distance array

void printSolution(int dist[], int parent[], int src) {

printf("Vertex\t Distance\tPath");


for (int i = 0; i < SIZE; i++) {

    printf("\n%d -> %d \t%d\t%d ", src, i, dist[i], src);

    printPath(parent, i);

}
}

// Function to implement Dijkstra's algorithm

void dijkstra(int graph[SIZE][SIZE], int src) {

int dist[SIZE]; // Array to store the shortest distance from source to i

bool visited[SIZE]; // Array to track visited vertices

int parent[SIZE]; // Array to store the parent node for each vertex in the shortest path tree


// Initialize all distances as infinite and visited array as false


for (int i = 0; i < SIZE; i++) {

    dist[i] = INT_MAX;

    visited[i] = false;

    parent[i] = -1;

}


// Distance of source vertex from itself is always 0

dist[src] = 0;

// Find shortest path for all vertices

for (int count = 0; count < SIZE - 1; count++) {

    int u = minDistance(dist, visited);


    
    visited[u] = true;
    
    for (int v = 0; v < SIZE; v++) {

        if (!visited[v] && graph[u][v] && dist[u] != INT_MAX && dist[u] + graph[u][v] < dist[v]) {

            dist[v] = dist[u] + graph[u][v];

            parent[v] = u;

        }


    }

}

printSolution(dist, parent, src);
}

int main() {

int graph[SIZE][SIZE] = {

    {0, 4, 0, 0, 0, 0},

    {4, 0, 8, 0, 0, 0},

    {0, 8, 0, 7, 0, 4},

    {0, 0, 7, 0, 9, 14},

    {0, 0, 0, 9, 0, 10},

    {0, 0, 4, 14, 10, 0}

};

int source = 0; // Source vertex

dijkstra(graph, source);

return 0;
}

0\1 knapsack algorithm #include <stdio.h>

#define MAX_ITEMS 100

// Structure to represent an item

typedef struct {

int value;

int weight;
} Item;

// Function to find the maximum of two integers

int max(int a, int b) {

return (a > b) ? a : b;
}

// Function to solve the 0/1 Knapsack problem

int knapsack(int W, Item items[], int n) {

int dp[MAX_ITEMS + 1][W + 1];

// Initialize the dynamic programming table

for (int i = 0; i <= n; i++) {

    for (int w = 0; w <= W; w++) {

        if (i == 0 || w == 0)

            dp[i][w] = 0;

        else if (items[i - 1].weight <= w)

            dp[i][w] = max(items[i - 1].value + dp[i - 1][w - items[i - 1].weight], dp[i - 1][w]);

        else

            dp[i][w] = dp[i - 1][w];

    }

}

return dp[n][W];
}

int main() {

Item items[] = {


    {60, 10},

    {100, 20},

    {120, 30}

};

int n = sizeof(items) / sizeof(items[0]);

int W = 50; // Knapsack capacity

int maxValue = knapsack(W, items, n);

printf("Maximum value: %d\n", maxValue);

return 0;
}

fractinal knapsack algorithm #include <stdio.h>

#include <stdbool.h>

// Structure to represent an item

typedef struct {

double value;

double weight;
} Item;

// Function to find the maximum of two doubles

double max(double a, double b) {

return (a > b) ? a : b;
}

// Function to compare items based on value per unit weight in descending order

int compareItems(const void* a, const void* b) {

Item* itemA = (Item*)a;

Item* itemB = (Item*)b;

double ratioA = itemA->value / itemA->weight;

double ratioB = itemB->value / itemB->weight;

if (ratioA < ratioB)

    return 1;

else if (ratioA > ratioB
)

    return -1;

else

    return 0;
}

// Function to solve the Fractional Knapsack problem

double fractionalKnapsack(int W, Item items[], int n) {

// Sort items based on value per unit weight

qsort(items, n, sizeof(Item), compareItems);

double totalValue = 0.0;

int remainingCapacity = W;

for (int i = 0; i < n; i++) {

    if (items[i].weight <= remainingCapacity) {

        // Take the whole item


        totalValue += items[i].value;

        remainingCapacity -= items[i].weight;

    } else {

        // Take a fraction of the item

        double fraction = (double)remainingCapacity / items[i].weight;

        totalValue += items[i].value * fraction;

        break;
    }

}

return totalValue;
}

int main() {

Item items[] = {

    {60, 10},

    {100, 20},

    {120, 30}

};

int n = sizeof(items) / sizeof(items[0]);

int W = 50; // Knapsack capacity

double maxValue = fractionalKnapsack(W, items, n);

printf("Maximum value: %.2lf\n", maxValue);

return 0;
}