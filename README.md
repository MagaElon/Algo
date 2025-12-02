# Algo
algorithm
import java.util.*;

public class Repairman {
    static final int INF = (int) 1e9;

    static class Task {
        int node, deadline, reward;
        Task(int n, int d, int r) {
            node = n; deadline = d; reward = r;
        }
    }

    public static int maxReward(int n, int[][] edges, Task[] tasks) {

        int k = tasks.length;

        // --------------------------------------------------
        // 1) Floyd Warshall: all-pairs shortest paths
        // --------------------------------------------------
        int[][] dist = new int[n][n];
        for (int i = 0; i < n; i++)
            Arrays.fill(dist[i], INF);
        for (int i = 0; i < n; i++)
            dist[i][i] = 0;

        for (int[] e : edges) {
            int u = e[0], v = e[1], w = e[2];
            dist[u][v] = Math.min(dist[u][v], w);
            dist[v][u] = Math.min(dist[v][u], w);
        }

        for (int m = 0; m < n; m++)
            for (int i = 0; i < n; i++)
                for (int j = 0; j < n; j++)
                    dist[i][j] = Math.min(dist[i][j], dist[i][m] + dist[m][j]);

        // --------------------------------------------------
        // 2) DP[mask][i] = earliest time finishing task i
        // --------------------------------------------------
        int[][] dp = new int[1 << k][k];
        for (int[] row : dp) Arrays.fill(row, INF);

        for (int i = 0; i < k; i++) {
            int travel = dist[0][tasks[i].node];
            if (travel <= tasks[i].deadline)
                dp[1 << i][i] = travel;
        }

        // --------------------------------------------------
        // 3) DP Transitions
        // --------------------------------------------------
        for (int mask = 0; mask < (1 << k); mask++) {
            for (int last = 0; last < k; last++) {
                if ((mask & (1 << last)) == 0) continue;
                if (dp[mask][last] == INF) continue;

                // try picking next task
                for (int next = 0; next < k; next++) {
                    if ((mask & (1 << next)) > 0) continue;

                    int arrival = dp[mask][last] + dist[tasks[last].node][tasks[next].node];

                    if (arrival <= tasks[next].deadline) {
                        int nextMask = mask | (1 << next);
                        dp[nextMask][next] = Math.min(dp[nextMask][next], arrival);
                    }
                }
            }
        }

        // --------------------------------------------------
        // 4) Compute maximum reward
        // --------------------------------------------------
        int answer = 0;

        for (int mask = 0; mask < (1 << k); mask++) {
            boolean feasible = false;
            for (int i = 0; i < k; i++)
                if (dp[mask][i] < INF)
                    feasible = true;

            if (!feasible) continue;

            int rewardSum = 0;
            for (int i = 0; i < k; i++)
                if ((mask & (1 << i)) > 0)
                    rewardSum += tasks[i].reward;

            answer = Math.max(answer, rewardSum);
        }

        return answer;
    }

    // ---------------------- TEST ------------------------
    public static void main(String[] args) {

        int n = 6;
        int[][] edges = {
            {0,1,4}, {0,2,6}, {1,3,5}, {2,3,2},
            {3,4,3}, {4,5,2}, {2,5,10}
        };

        Task[] tasks = {
            new Task(3, 10, 40),
            new Task(4, 15, 30),
            new Task(5, 25, 50)
        };

        System.out.println("Maximum reward = " + maxReward(n, edges, tasks));
    }
}
