# ruplayer-os

把無損音樂逐位元不變地經 USB 送到 DAC 的播放系統。分成三個專案，各自獨立製作，只靠固定的協定合作。

這裡是公開的技術文檔。三個專案的程式碼不公開。

## 三個專案

| 專案 | 做什麼 | 在哪裡執行 |
|---|---|---|
| **ruplayer-controller** | **播放器** Ruplayer：找歌、清單、佇列、控制 | 主電腦，Windows 原生視窗程式 |
| [**ruplayer-server**](docs/transport-os.md) | **播放端** Transport OS：取得歌曲、整首解碼、換歌，把整首歌送出去 | 目前是主電腦裡的虛擬機 |
| [**ruplayer-renderer**](docs/dac-os.md) | **輸出端** DAC OS：收下整首歌，核對後經 USB 播放 | 接 DAC 的那台電腦，從隨身碟開機 |

Transport OS 和 DAC OS 都是只做一件事的極簡 Linux。整個系統是一個 UEFI 開機檔，開機後全部在記憶體裡執行。它們的設計、取捨與實測數字在各自的文件：[Transport OS](docs/transport-os.md)、[DAC OS](docs/dac-os.md)。

播放端另有 Windows 版，和 Transport OS 裡的是同一份程式，由使用者選擇用哪一個。

```mermaid
flowchart LR
    S(["串流服務"])
    subgraph PC["主電腦（Windows）"]
        R["ruplayer-controller<br/>找歌、佇列、控制"]
        O["ruplayer-server<br/>Transport OS（虛擬機）<br/>取得歌曲、解碼、換歌"]
        E["Windows 版播放端"]
    end
    subgraph DP["DAC 電腦"]
        D["ruplayer-renderer<br/>DAC OS<br/>收完、核對、播放"]
    end
    A(["USB 輸出裝置<br/>自己的時脈來取"])
    S -->|"目錄、清單"| R
    R -->|"SSH：播放順序與指令"| O
    R -.->|"具名管道"| E
    S ==>|"FLAC"| O
    S -.->|"FLAC"| E
    O ==>|"網路線：整首樣本"| D
    E -.->|"網路線：整首樣本"| D
    D ==>|"USB"| A
```

粗線是使用 Transport OS 時的音樂路徑。虛線是改用 Windows 版播放端時的路徑。

## 一首歌怎麼走

1. 播放器把整份播放順序交給播放端。之後的換歌、循環與重試都由播放端決定，關掉播放器也會播完。
2. 播放端把 FLAC 放進記憶體：目前這首和後面四首。
3. 整首解碼成 32-bit 整數，原本的 16 或 24-bit 樣本放在高位元。
4. 把整首樣本連同 XXH64 核對碼送到 DAC 電腦。使用 Transport OS，而且和正在播的取樣率相同時，播放中就先送，緊接著放在後面，所以換歌沒有空檔；其他時候，輪到它才送。
5. DAC 電腦的網路卡把樣本直接寫進音樂記憶體，處理器不搬。收完整首，核對相同才播；不同就重送，連第一次最多三次。
6. USB 控制器直接從 DAC 電腦的音樂記憶體讀樣本，一次拿十秒的份量。快慢由輸出裝置自己的時脈決定：它裝得下就收。從記憶體到它，中間沒有任何處理器核心經手。

歌曲只在記憶體裡，不寫入磁碟。

## 設計原則

- **樣本原樣送出。** 不升頻、不混音、不調音量。DAC OS 的音量固定在 0 dB。
- **整首備妥才播放。** 歌曲收完並核對過才開始。播放中，兩台電腦之間只傳下一首，每首約 0.2 秒。
- **最佳化是步驟最少、干擾最少，不是速度。**
- **輸出裝置的時脈說了算。** 它自己來取樣本，電腦不必算每一包多長，音樂中間也不必準時。以前的做法是 USB 一次只排一包（1×1），2027-01-02 晚上起不再需要。
- **只為一種輸出裝置寫。** DAC OS 沒有 Linux 的音效系統，只有一支自己的小驅動。別的 USB DAC 不會有聲音。
- **DAC OS 只做兩件事**：收歌播放、SSH 登入。沒有安裝、更新、紀錄檔或音量功能。
- **播放端自己運作。** 取得歌曲與更新登入都由它自己進行，不靠播放器。
- **兩個系統各自獨立。** 各用各的 Linux、設定與建置環境，只有兩台電腦之間的協定相同。

## 程式之間怎麼溝通

| 從 | 到 | 方式 | 誰可以連 |
|---|---|---|---|
| 播放器 | Transport OS | SSH，一行一個 JSON | 只接受金鑰 |
| 播放器 | Windows 版播放端 | 具名管道，內容相同 | 只有同一台電腦 |
| 播放端 | DAC 電腦 | TCP 送歌與指令，UDP 尋找 DAC 電腦 | 只認一把配對金鑰 |
| Windows 版播放端 | 接在主電腦的 DAC | 共用記憶體，以 WASAPI 獨佔輸出 | 只有同一台電腦 |

- 播放端和 DAC 電腦之間的協定有版本編號，協定版本不同就不播放。
- 配對用來防止誤連。傳輸的內容沒有加密，只適合在自己的網路裡使用。

## 使用的技術

- 程式：Rust；DAC OS 自己的驅動是 C。Ruplayer 的介面使用 [Slint](https://slint.dev)。
- 兩個系統：Linux 7.3.11、[Buildroot](https://buildroot.org) 2026.11、BusyBox、Dropbear。

Ruplayer 的前身改自 [tzungli/roop2](https://github.com/tzungli/roop2)（MIT 授權）。
