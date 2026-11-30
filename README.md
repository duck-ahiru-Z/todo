# TODOアプリ

Streamlitで作った、タスクを追加してチェックできる小さなTODOアプリです。

## 使い方

1. タスクを入力して「追加」を押します。
2. タスク一覧のチェックボックスで完了を確認します。

## ローカルで動かす

Python 3 を用意し、リポジトリのディレクトリで仮想環境を作成します。

```sh
python -m venv .venv
```

Windows PowerShell では `.venv\Scripts\Activate.ps1`、macOS / Linux では `source .venv/bin/activate` で有効にします。

```sh
python -m pip install -r requirements.txt
python -m streamlit run todo.py
```

起動後、ターミナルに表示されるローカルURLを開きます。終了は Ctrl+C です。

## 保存について

タスク一覧は `st.session_state` に保持します。データベースやファイルへの永続保存はなく、セッションが失われるとタスクも失われます。削除・編集機能はありません。

## 構成

- `todo.py`: 画面、タスク追加、一覧表示
- `requirements.txt`: Streamlitの依存定義
