# Python 專案：安全模組化兩數之和計算器 (v2.0)

本專案為基礎 Python 運算程式的重構升級版。核心目標是透過**職責分離 (Separation of Concerns)** 的軟體設計原則，將「使用者輸入驗證」與「主運算邏輯」拆分為獨立模組。

本版本不僅能有效防止使用者輸入非數字資料而導致的系統崩潰，更優雅地整合了**隨時輸入 `q` 離開程式**的互動機制。

---

## 🛠️ 專案核心特點
1. **防禦性設計 (Defensive Programming)**：自動過濾使用者不小心輸入的前後空白，並忽略大小寫（`q` 與 `Q` 皆可識別）。
2. **異常處理 (Exception Handling)**：利用 `try-except` 機制捕捉 `ValueError`，確保髒資料不會觸發系統潰散。
3. **高重用性 (Reusability)**：將「安全獲取整數」封裝成獨立函式，未來若需擴充為三數相加或四則運算，皆不需重寫防錯邏輯。
4. **優雅退出機制**：內部函式透過拋出 `KeyboardInterrupt` 訊號，由主流程統一收尾，為命令列程式 (CLI) 的標準優秀實踐。

---

## 💻 完整原始碼 (含詳細中文註解)

```python
"""
專案名稱：模組化兩數之和計算器 (重構版)
專案目標：
  1. 建立可重複使用的安全輸入函式。
  2. 整合 try-except 機制，防止非數字輸入導致程式崩潰。
  3. 提供全域的 'q' 離開機制，提升使用者體驗。
"""

def get_safe_integer(prompt_text):
    """
    功能：安全地獲取使用者輸入的整數，並處理異常與離開指令。
    
    參數 (Arguments):
      prompt_text (str): 顯示在終端機畫面上提示使用者輸入的文字。
      
    回傳值 (Returns):
      int: 使用者輸入的有效整數。
      
    例外處理 (Raises):
      KeyboardInterrupt: 當使用者輸入 'q' 時拋出此異常，通知主程式準備結束。
    """
    while True:
        # 1. 獲取輸入，同時使用 .strip() 移除前後空白，.lower() 將英文字母轉為小寫
        user_input = input(prompt_text).strip().lower()
        
        # 2. 檢查使用者是否發出「離開」指令
        if user_input == 'q':
            # 拋出 Python 內建的「鍵盤中斷異常」，這是一種常見且優雅的跨函式通知機制
            raise KeyboardInterrupt 
        
        # 3. 嘗試將字串轉換為數字，並加入防錯保護
        try:
            # 如果字串是純數字（例如 "25"），會順利轉換並透過 return 結束此函式
            return int(user_input)
        except ValueError:
            # 如果轉換失敗（例如輸入 "abc"），int() 會拋出 ValueError，程式會被引導到這裡
            print("⚠️ 錯誤：偵測到非數字字元！請輸入「純整數」或輸入 'q' 結束程式。")
            print("-" * 40)  # 印出小分隔線，保持畫面整潔


def main():
    """
    功能：程式的主控制流程 (Main Control Flow)。
    """
    print("====================================")
    print("     歡迎使用兩數之和計算器 (v2.0)    ")
    print("   提示：在任何步驟輸入 'q' 即可結束程式 ")
    print("====================================\n")
    
    # 使用無限迴圈讓使用者可以重複進行多次計算，直到主動選擇離開
    while True:
        try:
            # 呼叫封裝好的函式來獲取第一個數字
            # 如果使用者此時輸入 'q'，get_safe_integer 內部會拋出 KeyboardInterrupt
            # 程式就會立刻中斷並跳到下方的 except KeyboardInterrupt 區塊
            num1 = get_safe_integer("請輸入第一個整數: ")
            
            # 呼叫同一個函式來獲取第二個數字（展現程式碼重複利用的價值）
            num2 = get_safe_integer("請輸入第二個整數: ")
            
            # 運算階段：當兩個數字都安全取得後，執行加法
            sum_result = num1 + num2
            
            # 輸出階段：印出最終結果
            print(f"\n✅ 計算成功：{num1} 加 {num2} 的和是: {sum_result}")
            print("=" * 40 + "\n") # 印出大分隔線，準備下一次計算
            
        except KeyboardInterrupt:
            # 統一在這裡捕捉從 get_safe_integer 傳過來的離開訊號
            print("\n👋 接收到離開指令，謝謝您的使用，再見！")
            
            # 使用 break 終止 main() 的 while 迴圈，優雅地結束整個程式
            break


# 這是 Python 的標準程式進入點防護線
# 當此檔案被直接執行時，__name__ 的值會是 "__main__"，此時就會觸發 main() 函式。
# 這樣做可以防止這個檔案被其他程式 import（匯入）時，主程式自作主張地自動跑起來。
if __name__ == "__main__":
    main()