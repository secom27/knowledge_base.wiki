# Streamlit

[Streamlit公式](https://streamlit.io/)

- 非常に簡単にappを作成できるマイクロWebフレームワーク
- ライブラリも充実している。

## インストール手順

- Pythonが入っているならpipコマンドでインストール可能

```sh
pip3 install streamlit
```

## LocalServer起動

```sh
streamlit run [pyfile]
```

## requirements.txtについて

- 利用している外部ライブラリを記述するファイル
- streamlit, numpy, pandasなど

```bash
# streamlitのバージョンを知りたい場合
pip freeze | grep streamlit # streamlit==1.49.1など表示される
```