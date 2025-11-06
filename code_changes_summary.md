# コード変更履歴

今回、Next.jsとFastAPIの連携演習課題を進めるにあたり、以下のコード修正を行いました。

## 1. `backend/app.py`

### 変更点1: `HTTPException` のインポート追加

`echo` エンドポイントで `HTTPException` が使用されていましたが、インポートされていなかったため追加しました。

#### 変更前
```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from pydantic import BaseModel
```

#### 変更後
```python
from fastapi import FastAPI, HTTPException
from fastapi.middleware.cors import CORSMiddleware
from pydantic import BaseModel
```

### 変更点2: `/api/divide/{id}` エンドポイントの追加

「数値を2で割る」機能を実現するため、新しいGETエンドポイントを追加しました。

#### 変更前
```python
# Must課題②-1【割り算API】フロントエンドから送られた数値を2で割ってレスポンスするエンドポイントを以下に作成してください
# 【注意！】この課題は生成AIを使わずにトライください！（上記の既存エンドポイントをアレンジしてみてください）
# 整数は「int(*integer)」型、文字列は「str(*string)」型になります
```

#### 変更後
```python
# Must課題②-1【割り算API】フロントエンドから送られた数値を2で割ってレスポンスするエンドポイントを以下に作成してください
# 【注意！】この課題は生成AIを使わずにトライください！（上記の既存エンドポイントをアレンジしてみてください）
# 整数は「int(*integer)」型、文字列は「str(*string)」型になります
@app.get("/api/divide/{id}")
def divide(id: int):
    print("divide")
    divided_value = id / 2
    return {"divided_value": divided_value}
```

### 変更点3: `/api/charcount` エンドポイントの追加

「文字数カウント」機能を実現するため、新しいPOSTエンドポイントを追加しました。

#### 変更前
```python
# Want課題①-1【文字数カウントAPI】フロントエンドから送られた文字列をカウントしてレスポンスするエンドポイントを以下に作成してください
# 【注意！】この課題は生成AIを使わずにトライください！（上記の既存エンドポイントをアレンジしてみてください）
# 整数は「int(*integer)」型、文字列は「str(*string)」型になります
# 文字数のカウントは、len関数でカウントできます *例:text_length = len(カウントしたい文字列)
```

#### 変更後
```python
# Want課題①-1【文字数カウントAPI】フロントエンドから送られた文字列をカウントしてレスポンスするエンドポイントを以下に作成してください
# 【注意！】この課題は生成AIを使わずにトライください！（上記の既存エンドポイントをアレンジしてみてください）
# 整数は「int(*integer)」型、文字列は「str(*string)」型になります
# 文字数のカウントは、len関数でカウントできます *例:text_length = len(カウントしたい文字列)
@app.post("/api/charcount")
def charcount(message: EchoMessage):
    print("charcount")
    if not message:
        raise HTTPException(status_code=400, detail="Invalid JSON")

    text_length = len(message.message) if message.message else 0
    return {"text_length": text_length}
```

### 変更点4: `/api/hello` エンドポイントのレスポンス修正

`Must課題①-2` の指示に従い、`/api/hello` エンドポイントのレスポンスメッセージを修正しました。

#### 変更前
```python
@app.get("/api/hello")
def hello_world():
    return {"message": "Hello World by FastAPI"}
```

#### 変更後
```python
@app.get("/api/hello")
def hello_world():
    return {"message": "Hello レゴ"}
```

## 2. `frontend/src/app/page.jsx`

### 変更点1: 割り算と文字数カウント機能の追加

「数値を2で割る」機能と「文字数カウント」機能の `useState` 変数、API呼び出し関数、およびUI要素を追加しました。

#### 変更前
```javascript
  // useStateを使った値（状態）管理
  const [getMessage, setGetMessage] = useState('');
  const [multiplyNumber, setMultiplyNumber] = useState('');
  const [multiplyResult, setMultiplyResult] = useState('');
  const [postMessage, setPostMessage] = useState('');
  const [postResult, setPostResult] = useState('');

  // Must課題②:割り算用のuseState関数を追加


  // Want課題①:文字列カウント用のuseStateを追加


  // FastAPIのエンドポイント設定
  const handleGetRequest = async () => {
    try {
      const response = await fetch('http://localhost:8000/api/hello');
      const data = await response.json();
      setGetMessage(data.message);
    } catch (error) {
      console.error('Error:', error);
    }
  };

  const handleMultiplyRequest = async () => {
    try {
      const response = await fetch(`http://localhost:8000/api/multiply/${multiplyNumber}`);
      const data = await response.json();
      setMultiplyResult(data.doubled_value.toString());
    } catch (error) {
      console.error('Error:', error);
    }
  };

  // Must課題②:割り算用の関数追加


	// Want課題①:文字列カウント用の関数を追加


  const handlePostRequest = async () => {
    try {
      const response = await fetch('http://localhost:8000/api/echo', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify({ message: postMessage }),
      });
      const data = await response.json();
      setPostResult(data.message);
    } catch (error) {
      console.error('Error:', error);
    }
  };

  // ユーザーインターフェースの構築
  return (
    <div className="p-8">
      <h1 className="text-2xl font-bold mb-6">Next.jsとFastAPIの連携アプリ</h1>
      <div className="space-y-8">
        {/* GETリクエスト */}

        {/* Must課題①-2:
          　・変更前：サーバーからのGET応答: Hello World by FastAPI
          　・変更後：サーバーからのGET応答: Hello レゴ（自身の氏名）*/}
        <section>
          <h2 className="text-xl font-bold mb-4">GETリクエストを送信</h2>
          <button
            onClick={handleGetRequest}
            className="bg-blue-500 hover:bg-blue-600 text-white px-4 py-2 rounded"
          >
            GETリクエストを送信
          </button>
          {getMessage && (
            <p className="mt-2">サーバーからのGET応答: {getMessage}</p>
          )}
        </section>

        <section>
          <h2 className="text-xl font-bold mb-4">IDを指定してGETリクエストを送信</h2>
          <div className="flex gap-2">
            <input
              type="number"
              value={multiplyNumber}
              onChange={(e) => setMultiplyNumber(e.target.value)}
              className="border rounded px-2 py-1"
            />
            <button
              onClick={handleMultiplyRequest}
              className="bg-blue-500 hover:bg-blue-600 text-white px-4 py-2 rounded"
            >
              送信
            </button>
          </div>
          {multiplyResult && (
            <p className="mt-2">FastAPIからの応答: {multiplyResult}</p>
          )}
        </section>

        {/* Must課題②-2:
          上記の「数値を2倍にするリクエストを送信」を参考に、「数値を2で割るリクエストを送信」を作成してください
          「Must課題②-1で作成したエンドポイント(app.py)」へリクエストを送り、2で割った数値を受け取り、表示するようにしてください
          なお、上段にuseState関数を追加し、「数値を半分にするリクエストを送信」を押した後に、レスポンスが表示されるようにしてください
        {/*【注意！】この課題は生成AIを使わずにトライください！（上記の既存関数をアレンジして呼び出してください）*/}
        <section>
        </section>

        {/* POSTリクエスト */}
        <section>
          <h2 className="text-xl font-bold mb-4">POSTリクエストを送信</h2>
          <div className="flex gap-2">
            <input
              type="text"
              value={postMessage}
              onChange={(e) => setPostMessage(e.target.value)}
              className="border rounded px-2 py-1"
            />
            <button
              onClick={handlePostRequest}
              className="bg-blue-500 hover:bg-blue-600 text-white px-4 py-2 rounded"
            >
              送信
            </button>
          </div>
          {postResult && (
            <p className="mt-2">FastAPIからのPOST応答: {postResult}</p>
          )}
        </section>

        {/* Want課題①-2:
          「文字数をカウントするリクエストを送信」を作成してください
          app.pyの「Want課題①-1で自作したエンドポイント」へリクエストを送り、文字数を受け取り、表示するようにしてください
          useState関数を追加し、「文字数をカウントするリクエストを送信」を押した後にレスポンスが表示されるようにしてください
        {/*【注意！】この課題は生成AIを使わずにトライください！（上記の既存関数をアレンジして呼び出してください）*/}
        <section>
        </section>

      </div>
    </div>
  );
}
```

#### 変更後
```javascript
  // useStateを使った値（状態）管理
  const [getMessage, setGetMessage] = useState('');
  const [multiplyNumber, setMultiplyNumber] = useState('');
  const [multiplyResult, setMultiplyResult] = useState('');
  const [postMessage, setPostMessage] = useState('');
  const [postResult, setPostResult] = useState('');

  // Must課題②:割り算用のuseState関数を追加
  const [divideNumber, setDivideNumber] = useState('');
  const [divideResult, setDivideResult] = useState('');

  // Want課題①:文字列カウント用のuseStateを追加
  const [charCountMessage, setCharCountMessage] = useState('');
  const [charCountResult, setCharCountResult] = useState('');

  // FastAPIのエンドポイント設定
  const handleGetRequest = async () => {
    try {
      const response = await fetch('http://localhost:8000/api/hello');
      const data = await response.json();
      setGetMessage(data.message);
    } catch (error) {
      console.error('Error:', error);
    }
  };

  const handleMultiplyRequest = async () => {
    try {
      const response = await fetch(`http://localhost:8000/api/multiply/${multiplyNumber}`);
      const data = await response.json();
      setMultiplyResult(data.doubled_value.toString());
    } catch (error) {
      console.error('Error:', error);
    }
  };

  // Must課題②:割り算用の関数追加
  const handleDivideRequest = async () => {
    try {
      const response = await fetch(`http://localhost:8000/api/divide/${divideNumber}`);
      const data = await response.json();
      setDivideResult(data.divided_value.toString());
    } catch (error) {
      console.error('Error:', error);
    }
  };

	// Want課題①:文字列カウント用の関数を追加
  const handleCharCountRequest = async () => {
    try {
      const response = await fetch('http://localhost:8000/api/charcount', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify({ message: charCountMessage }),
      });
      const data = await response.json();
      setCharCountResult(data.text_length.toString());
    } catch (error) {
      console.error('Error:', error);
    }
  };

  const handlePostRequest = async () => {
    try {
      const response = await fetch('http://localhost:8000/api/echo', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify({ message: postMessage }),
      });
      const data = await response.json();
      setPostResult(data.message);
    } catch (error) {
      console.error('Error:', error);
    }
  };

  // ユーザーインターフェースの構築
  return (
    <div className="p-8">
      <h1 className="text-2xl font-bold mb-6">Next.jsとFastAPIの連携アプリ</h1>
      <div className="space-y-8">
        {/* GETリクエスト */}

        {/* Must課題①-2:
          　・変更前：サーバーからのGET応答: Hello World by FastAPI
          　・変更後：サーバーからのGET応答: Hello レゴ（自身の氏名）*/}
        <section>
          <h2 className="text-xl font-bold mb-4">GETリクエストを送信</h2>
          <button
            onClick={handleGetRequest}
            className="bg-blue-500 hover:bg-blue-600 text-white px-4 py-2 rounded"
          >
            GETリクエストを送信
          </button>
          {getMessage && (
            <p className="mt-2">サーバーからのGET応答: {getMessage}</p>
          )}
        </section>

        <section>
          <h2 className="text-xl font-bold mb-4">IDを指定してGETリクエストを送信</h2>
          <div className="flex gap-2">
            <input
              type="number"
              value={multiplyNumber}
              onChange={(e) => setMultiplyNumber(e.target.value)}
              className="border rounded px-2 py-1"
            />
            <button
              onClick={handleMultiplyRequest}
              className="bg-blue-500 hover:bg-blue-600 text-white px-4 py-2 rounded"
            >
              送信
            </button>
          </div>
          {multiplyResult && (
            <p className="mt-2">FastAPIからの応答: {multiplyResult}</p>
          )}
        </section>

        {/* Must課題②-2:
          上記の「数値を2倍にするリクエストを送信」を参考に、「数値を2で割るリクエストを送信」を作成してください
          「Must課題②-1で作成したエンドポイント(app.py)」へリクエストを送り、2で割った数値を受け取り、表示するようにしてください
          なお、上段にuseState関数を追加し、「数値を半分にするリクエストを送信」を押した後に、レスポンスが表示されるようにしてください
        {/*【注意！】この課題は生成AIを使わずにトライください！（上記の既存関数をアレンジして呼び出してください）*/}
        <section>
            <h2 className="text-xl font-bold mb-4">数値を2で割るリクエストを送信</h2>
            <div className="flex gap-2">
                <input
                type="number"
                value={divideNumber}
                onChange={(e) => setDivideNumber(e.target.value)}
                className="border rounded px-2 py-1"
                />
                <button
                onClick={handleDivideRequest}
                className="bg-green-500 hover:bg-green-600 text-white px-4 py-2 rounded"
                >
                送信
                </button>
            </div>
            {divideResult && (
                <p className="mt-2">FastAPIからの応答 (割り算): {divideResult}</p>
            )}
        </section>

        {/* POSTリクエスト */}
        <section>
          <h2 className="text-xl font-bold mb-4">POSTリクエストを送信</h2>
          <div className="flex gap-2">
            <input
              type="text"
              value={postMessage}
              onChange={(e) => setPostMessage(e.target.value)}
              className="border rounded px-2 py-1"
            />
            <button
              onClick={handlePostRequest}
              className="bg-blue-500 hover:bg-blue-600 text-white px-4 py-2 rounded"
            >
              送信
            </button>
          </div>
          {postResult && (
            <p className="mt-2">FastAPIからのPOST応答: {postResult}</p>
          )}
        </section>

        {/* Want課題①-2:
          「文字数をカウントするリクエストを送信」を作成してください
          app.pyの「Want課題①-1で自作したエンドポイント」へリクエストを送り、文字数を受け取り、表示するようにしてください
          useState関数を追加し、「文字数をカウントするリクエストを送信」を押した後にレスポンスが表示されるようにしてください
        {/*【注意！】この課題は生成AIを使わずにトライください！（上記の既存関数をアレンジして呼び出してください）*/}
        <section>
            <h2 className="text-xl font-bold mb-4">文字数をカウントするリクエストを送信</h2>
            <div className="flex gap-2">
                <input
                type="text"
                value={charCountMessage}
                onChange={(e) => setCharCountMessage(e.target.value)}
                className="border rounded px-2 py-1"
                />
                <button
                onClick={handleCharCountRequest}
                className="bg-purple-500 hover:bg-purple-600 text-white px-4 py-2 rounded"
                >
                送信
                </button>
            </div>
            {charCountResult && (
                <p className="mt-2">FastAPIからの応答 (文字数): {charCountResult}</p>
            )}
        </section>
      </div>
    </div>
  );
}
```