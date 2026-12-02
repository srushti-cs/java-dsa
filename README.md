
//DISK USAGE//
pwd
mkdir Os_pract1
cd Os_pract1
pwd
nano Os_pract1.sh

#!/bin/bash

echo "================================================================="
echo "                  FILE SYSTEM DISK SPACE USAGE                   "
echo "================================================================="

printf "%-25s %-10s %-10s %-10s %-10s\n" \
    "File System" "Total" "Used" "Available" "Usage%"

echo "-----------------------------------------------------------------"

df -h | tail -n +2 | while read filesystem total used available usage mount
do
    printf "%-25s %-10s %-10s %-10s %-10s\n" \
        "$filesystem" "$total" "$used" "$available" "$usage"
done

echo "================================================================="

cntl+o
enter
ctrl+x

chmod +x Os_pract1.sh
./Os_pract1.sh

//FILE_AND DIREEECTORY_OPERATIONS

mkdir Os_pract2
cd Os_pract2
nano pract2.sh
#!/bin/bash

while true
do
    echo "========== FILE AND DIRECTORY MENU =========="
    echo "1. Create file"
    echo "2. Display file"
    echo "3. Copy file"
    echo "4. Rename file"
    echo "5. Delete file"
    echo "6. Create directory"
    echo "7. List directory"
    echo "8. Delete directory"
    echo "9. Exit"

    echo "Enter your choice:"
    read choice

    case $choice in
        1)
            echo "Enter file name:"
            read fileName
            touch "$fileName"
            echo "File created."
            ;;

        2)
            echo "Enter file name:"
            read fileName

            if [ -f "$fileName" ]; then
                cat "$fileName"
            else
                echo "File not found."
            fi
            ;;

        3)
            echo "Enter source file:"
            read sourceFile
            echo "Enter destination:"
            read destination
            cp "$sourceFile" "$destination"
            echo "Copy command completed."
            ;;

        4)
            echo "Enter old file name:"
            read oldName
            echo "Enter new file name:"
            read newName
            mv "$oldName" "$newName"
            echo "Rename command completed."
            ;;

        5)
            echo "Enter file name:"
            read fileName
            rm -i "$fileName"
            ;;

        6)
            echo "Enter directory name:"
            read directoryName
            mkdir -p "$directoryName"
            echo "Directory created."
            ;;

        7)
            echo "Enter directory path (use . for current directory):"
            read directoryName
            ls -la "$directoryName"
            ;;

        8)
            echo "Enter empty directory name:"
            read directoryName
            rmdir "$directoryName"
            ;;

        9)
            echo "Exiting..."
            exit 0
            ;;

        *)
            echo "Invalid choice."
            ;;
    esac
done

chmod +x pract2.sh
./pract2.sh


//Set permission 

mkdir Os_pract3
cd Os_pract3
pwd 
echo "hello Linux" > Srushti.txt
nano pract3.sh
#!/bin/bash

echo "Enter file or directory path:"
read filePath

if [ ! -e "$filePath" ]; then
    echo "Path does not exist."
    exit 1
fi

echo "Current permissions:"
ls -ld "$filePath"

echo "Enter permission (for example 755, 644):"
read permission

chmod "$permission" "$filePath"

echo "Updated permissions:"
ls -ld "$filePath"

echo "Permission update completed."

chmod +x pract3.sh
./pract3.sh


//CPU SCHEDULING

#include <iostream>
#include <iomanip>

#define MAX 10

using namespace std;

struct Process {
    int pid, at, bt, pr, wt, tat, ct, rem;
};


void inputProcesses(Process p[], int& n) {
    cout << "Enter number of processes (1-" << MAX << "): ";
    cin >> n;


    while (n <= 0 || n > MAX) {
        cout << "Invalid! Enter between 1 and " << MAX << ": ";
        cin >> n;
    }

    for (int i = 0; i < n; i++) {
        p[i].pid = i + 1;
        cout << "\n--- Process P" << i + 1 << " ---\n";
        cout << "Arrival Time: ";
        cin >> p[i].at;
        cout << "Burst Time: ";
        cin >> p[i].bt;
        cout << "Priority (lower = higher): ";
        cin >> p[i].pr;
    }
}


void show(Process p[], int n) {
    double w = 0, t = 0;

    // Sort by PID for a clean output table
    for (int i = 0; i < n - 1; i++) {
        for (int j = i + 1; j < n; j++) {
            if (p[i].pid > p[j].pid) {
                Process temp = p[i];
                p[i] = p[j];
                p[j] = temp;
            }
        }
    }

    cout << "\nPID\tAT\tBT\tPR\tCT\tTAT\tWT\n";
    for (int i = 0; i < n; i++) {
        cout << "P" << p[i].pid << "\t"
             << p[i].at << "\t"
             << p[i].bt << "\t"
             << p[i].pr << "\t"
             << p[i].ct << "\t"
             << p[i].tat << "\t"
             << p[i].wt << "\n";
        w += p[i].wt;
        t += p[i].tat;
    }

    cout << fixed << setprecision(2);
    cout << "\nAverage WT  = " << (w / n);
    cout << "\nAverage TAT = " << (t / n) << "\n";
}

/* 1. FCFS with Arrival Time */
void fcfs(Process p[], int n) {
    // Sort by Arrival Time (tie-break by PID)
    for (int i = 0; i < n - 1; i++) {
        for (int j = i + 1; j < n; j++) {
            if (p[i].at > p[j].at || (p[i].at == p[j].at && p[i].pid > p[j].pid)) {
                Process temp = p[i];
                p[i] = p[j];
                p[j] = temp;
            }
        }
    }

    int time = 0;
    for (int i = 0; i < n; i++) {
        if (time < p[i].at) time = p[i].at; // CPU waits if idle
        time += p[i].bt;
        p[i].ct = time;
        p[i].tat = p[i].ct - p[i].at;
        p[i].wt = p[i].tat - p[i].bt;
    }
    cout << "\n--- FCFS ---";
    show(p, n);
}

/* 2. SJF Non-Preemptive with Arrival Time */
void sjf(Process p[], int n) {
    int time = 0, done = 0;
    bool completed[MAX] = {false};

    while (done < n) {
        int idx = -1;
        for (int i = 0; i < n; i++) {
            if (!completed[i] && p[i].at <= time) {
                if (idx == -1 || p[i].bt < p[idx].bt ||
                   (p[i].bt == p[idx].bt && p[i].at < p[idx].at)) {
                    idx = i;
                }
            }
        }

        if (idx == -1) {
            time++; // CPU idle until next process arrives
        } else {
            time += p[idx].bt;
            p[idx].ct = time;
            p[idx].tat = p[idx].ct - p[idx].at;
            p[idx].wt = p[idx].tat - p[idx].bt;
            completed[idx] = true;
            done++;
        }
    }
    cout << "\n--- SJF Non-Preemptive ---";
    show(p, n);
}

/* 3. SJF Preemptive (SRTF) with Arrival Time */
void srtf(Process p[], int n) {
    int time = 0, done = 0;
    for (int i = 0; i < n; i++) p[i].rem = p[i].bt;

    while (done < n) {
        int idx = -1;
        for (int i = 0; i < n; i++) {
            if (p[i].rem > 0 && p[i].at <= time) {
                if (idx == -1 || p[i].rem < p[idx].rem ||
                   (p[i].rem == p[idx].rem && p[i].at < p[idx].at)) {
                    idx = i;
                }
            }
        }

        if (idx == -1) {
            time++; // CPU idle
        } else {
            p[idx].rem--;
            time++;
            if (p[idx].rem == 0) {
                p[idx].ct = time;
                p[idx].tat = p[idx].ct - p[idx].at;
                p[idx].wt = p[idx].tat - p[idx].bt;
                done++;
            }
        }
    }
    cout << "\n--- SJF Preemptive (SRTF) ---";
    show(p, n);
}

/* 4. Round Robin with Arrival Time */
void rr(Process p[], int n) {
    int q, time = 0, done = 0;
    cout << "Enter Time Quantum: ";
    cin >> q;

    // Sort by Arrival Time first
    for (int i = 0; i < n - 1; i++) {
        for (int j = i + 1; j < n; j++) {
            if (p[i].at > p[j].at || (p[i].at == p[j].at && p[i].pid > p[j].pid)) {
                Process temp = p[i];
                p[i] = p[j];
                p[j] = temp;
            }
        }
    }

    int queue[MAX * 10], front = 0, rear = 0;
    bool inQueue[MAX] = {false};

    for (int i = 0; i < n; i++) p[i].rem = p[i].bt;

    time = p[0].at;
    for (int i = 0; i < n; i++) {
        if (p[i].at <= time) {
            queue[rear++] = i;
            inQueue[i] = true;
        }
    }

    while (done < n) {
        if (front == rear) { // Queue empty, jump to next arrival
            for (int i = 0; i < n; i++) {
                if (p[i].rem > 0) {
                    time = p[i].at;
                    queue[rear++] = i;
                    inQueue[i] = true;
                    break;
                }
            }
        }

        int idx = queue[front++];
        int exec = (p[idx].rem < q) ? p[idx].rem : q;
        p[idx].rem -= exec;
        time += exec;

        // Add newly arrived processes before re-queuing current process
        for (int i = 0; i < n; i++) {
            if (!inQueue[i] && p[i].rem > 0 && p[i].at <= time) {
                queue[rear++] = i;
                inQueue[i] = true;
            }
        }

        if (p[idx].rem > 0) {
            queue[rear++] = idx;
        } else {
            p[idx].ct = time;
            p[idx].tat = p[idx].ct - p[idx].at;
            p[idx].wt = p[idx].tat - p[idx].bt;
            done++;
        }
    }
    cout << "\n--- Round Robin ---";
    show(p, n);
}

/* 5. Priority Non-Preemptive with Arrival Time */
void priorityScheduling(Process p[], int n) {
    int time = 0, done = 0;
    bool completed[MAX] = {false};

    while (done < n) {
        int idx = -1;
        for (int i = 0; i < n; i++) {
            if (!completed[i] && p[i].at <= time) {
                if (idx == -1 || p[i].pr < p[idx].pr ||
                   (p[i].pr == p[idx].pr && p[i].at < p[idx].at)) {
                    idx = i;
                }
            }
        }

        if (idx == -1) {
            time++; // CPU idle
        } else {
            time += p[idx].bt;
            p[idx].ct = time;
            p[idx].tat = p[idx].ct - p[idx].at;
            p[idx].wt = p[idx].tat - p[idx].bt;
            completed[idx] = true;
            done++;
        }
    }
    cout << "\n--- Priority Non-Preemptive ---";
    show(p, n);
}

int main() {
    Process p[MAX], original[MAX];
    int n = 0, ch;

    inputProcesses(p, n);

    do {
        cout << "\n\n===== PROCESS SCHEDULER MENU ====="
             << "\n1. FCFS"
             << "\n2. SJF Non-Preemptive"
             << "\n3. SJF Preemptive (SRTF)"
             << "\n4. Round Robin"
             << "\n5. Priority Non-Preemptive"
             << "\n6. Re-enter Process Data"
             << "\n7. Exit"
             << "\nEnter your choice: ";
        cin >> ch;

        for (int i = 0; i < n; i++) original[i] = p[i];

        switch (ch) {
            case 1: fcfs(p, n); break;
            case 2: sjf(p, n); break;
            case 3: srtf(p, n); break;
            case 4: rr(p, n); break;
            case 5: priorityScheduling(p, n); break;
            case 6: inputProcesses(p, n); continue;
            case 7: cout << "Exiting program...\n"; break;
            default: cout << "Invalid choice! Try again.\n";
        }

        for (int i = 0; i < n; i++) p[i] = original[i];

    } while (ch != 7);

    return 0;
}

//PAGE REPLACEMENT

#include <iostream>
using namespace std;

void printFrames(int frames[], int frameCount, int page) {
    cout << "Page " << page << ": ";
    for (int i = 0; i < frameCount; i++) {
        if (frames[i] == -1) {
            cout << "- ";
        } else {
            cout << frames[i] << " ";
        }
    }
    cout << endl;
}

void FIFO(int pages[], int n, int frameCount) {
    int frames[10];
    for (int i = 0; i < frameCount; i++) frames[i] = -1;

    int front = 0, pageFaults = 0;

    for (int i = 0; i < n; i++) {
        bool found = false;
        for (int j = 0; j < frameCount; j++) {
            if (frames[j] == pages[i]) {
                found = true;
                break;
            }
        }

        if (!found) {
            frames[front] = pages[i];
            front = (front + 1) % frameCount;
            pageFaults++;
        }
        printFrames(frames, frameCount, pages[i]);
    }
    cout << "Total Page Faults (FIFO): " << pageFaults << endl;
}

void LRU(int pages[], int n, int frameCount) {
    int frames[10], counter[10];
    for (int i = 0; i < frameCount; i++) {
        frames[i] = -1;
        counter[i] = 0;
    }

    int time = 0, pageFaults = 0;

    for (int i = 0; i < n; i++) {
        bool found = false;
        for (int j = 0; j < frameCount; j++) {
            if (frames[j] == pages[i]) {
                found = true;
                counter[j] = ++time;
                break;
            }
        }

        if (!found) {
            int minIndex = 0;
            for (int j = 1; j < frameCount; j++) {
                if (counter[j] < counter[minIndex]) {
                    minIndex = j;
                }
            }
            frames[minIndex] = pages[i];
            counter[minIndex] = ++time;
            pageFaults++;
        }
        printFrames(frames, frameCount, pages[i]);
    }
    cout << "Total Page Faults (LRU): " << pageFaults << endl;
}

int findOptimal(int pages[], int frames[], int n, int index, int frameCount) {
    int farthest = index, pos = -1;

    for (int i = 0; i < frameCount; i++) {
        int j;
        for (j = index + 1; j < n; j++) {
            if (frames[i] == pages[j]) {
                if (j > farthest) {
                    farthest = j;
                    pos = i;
                }
                break;
            }
        }
        if (j == n) return i;
    }
    return (pos == -1) ? 0 : pos;
}

void Optimal(int pages[], int n, int frameCount) {
    int frames[10];
    for (int i = 0; i < frameCount; i++) frames[i] = -1;

    int pageFaults = 0;

    for (int i = 0; i < n; i++) {
        bool found = false;
        for (int j = 0; j < frameCount; j++) {
            if (frames[j] == pages[i]) {
                found = true;
                break;
            }
        }

        if (!found) {
            int pos = findOptimal(pages, frames, n, i, frameCount);
            frames[pos] = pages[i];
            pageFaults++;
        }
        printFrames(frames, frameCount, pages[i]);
    }
    cout << "Total Page Faults (Optimal): " << pageFaults << endl;
}

int main() {
    int n, frameCount, choice;
    int pages[50];

    cout << "Enter number of pages: ";
    cin >> n;

    cout << "Enter page reference string: ";
    for (int i = 0; i < n; i++) {
        cin >> pages[i];
    }

    cout << "Enter number of frames: ";
    cin >> frameCount;

    cout << "\n1. FIFO\n2. LRU\n3. Optimal\nEnter choice: ";
    cin >> choice;
    cout << endl;

    if (choice == 1) {
        FIFO(pages, n, frameCount);
    } else if (choice == 2) {
        LRU(pages, n, frameCount);
    } else if (choice == 3) {
        Optimal(pages, n, frameCount);
    } else {
        cout << "Invalid choice\n";
    }

    return 0;
}

//BANKERS

#include <iostream>
using namespace std;

bool isSafe(int alloc[10][10], int maxm[10][10], int avail[10], int n, int m) {
    int work[10];
    int finish[10] = {0};
    int safeSeq[10];
    int k = 0;

    for (int i = 0; i < m; i++) {
        work[i] = avail[i];
    }

    while (true) {
        bool found = false;
        for (int i = 0; i < n; i++) {
            if (!finish[i]) {
                bool canRun = true;
                for (int j = 0; j < m; j++) {
                    if (maxm[i][j] - alloc[i][j] > work[j]) {
                        canRun = false;
                        break;
                    }
                }
                if (canRun) {
                    for (int j = 0; j < m; j++) {
                        work[j] += alloc[i][j];
                    }
                    finish[i] = 1;
                    safeSeq[k++] = i;
                    found = true;
                }
            }
        }
        if (!found) {
            break;
        }
    }

    for (int i = 0; i < n; i++) {
        if (!finish[i]) {
            return false;
        }
    }

    cout << "Safe Sequence: ";
    for (int i = 0; i < n; i++) {
        cout << "P" << safeSeq[i] << (i == n - 1 ? "\n" : " -> ");
    }
    return true;
}

int main() {
    int n, m;
    cout << "Enter number of processes: ";
    cin >> n;
    cout << "Enter number of resource types: ";
    cin >> m;

    int alloc[10][10], maxm[10][10], avail[10];

    cout << "Enter Allocation matrix:\n";
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < m; j++) {
            cin >> alloc[i][j];
        }
    }

    cout << "Enter Max matrix:\n";
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < m; j++) {
            cin >> maxm[i][j];
        }
    }

    cout << "Enter Available resources:\n";
    for (int j = 0; j < m; j++) {
        cin >> avail[j];
    }

    if (isSafe(alloc, maxm, avail, n, m)) {
        cout << "System is initially in a SAFE state.\n";
    } else {
        cout << "System is NOT in a SAFE state initially.\n";
        return 0;
    }

    int choice;
    cout << "\n1. Increase Available (add new resources)\n";
    cout << "2. Decrease Available (remove resources)\n";
    cout << "Enter choice: ";
    cin >> choice;

    int change[10];
    cout << "Enter change for each resource type:\n";
    for (int j = 0; j < m; j++) {
        cin >> change[j];
    }

    if (choice == 1) {
        for (int j = 0; j < m; j++) {
            avail[j] += change[j];
        }
        cout << "\nAvailable increased. Rechecking safety...\n";
    } else if (choice == 2) {
        for (int j = 0; j < m; j++) {
            avail[j] -= change[j];
            if (avail[j] < 0) {
                avail[j] = 0;
            }
        }
        cout << "\nAvailable decreased. Rechecking safety...\n";
    } else {
        cout << "Invalid choice.\n";
        return 0;
    }

    if (isSafe(alloc, maxm, avail, n, m)) {
        cout << "System remains in a SAFE state.\n";
    } else {
        cout << "System is now UNSAFE (possible deadlock).\n";
    }

    return 0;
}

//BANKERS B

#include <stdio.h>

int main()
{
    int n, m;

    int allocation[10][10], maximum[10][10];
    int need[10][10], available[10], work[10];
    int finished[10] = {0};

    int safeSequence[10], count = 0;

    printf("Enter processes and resource types: ");
    scanf("%d%d", &n, &m);

    printf("Enter Allocation Matrix:\n");

    for (int i = 0; i < n; i++)
        for (int j = 0; j < m; j++)
            scanf("%d", &allocation[i][j]);

    printf("Enter Maximum Matrix:\n");

    for (int i = 0; i < n; i++)
        for (int j = 0; j < m; j++) {
            scanf("%d", &maximum[i][j]);
            need[i][j] = maximum[i][j] - allocation[i][j];
        }

    printf("Enter Available Resources:\n");

    for (int j = 0; j < m; j++) {
        scanf("%d", &available[j]);
        work[j] = available[j];
    }

    while (count < n) {
        int found = 0;

        for (int i = 0; i < n; i++) {
            if (finished[i])
                continue;

            int canFinish = 1;

            for (int j = 0; j < m; j++)
                if (need[i][j] > work[j])
                    canFinish = 0;

            if (canFinish) {
                for (int j = 0; j < m; j++)
                    work[j] += allocation[i][j];

                safeSequence[count++] = i;
                finished[i] = 1;
                found = 1;
            }
        }

        if (!found)
            break;
    }

    if (count == n) {
        printf("Safe state.\n");
        printf("Safe sequence: ");

        for (int i = 0; i < n; i++)
            printf("P%d ", safeSequence[i]);

        printf("\n");
    } else {
        printf("Unsafe state. No safe sequence exists.\n");
    }

    return 0;
}






nano banker_safety.c

----------code-----------

gcc banker_safety.c -o banker_safety
./banker_safety



Explanation:
- Calculate the Need Matrix.
- Compare Need with Available Work.
- If a process can finish, release its allocated resources.
- Repeat until all processes finish or no further process can proceed.
- If all finish, the system is safe
