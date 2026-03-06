# Political Bias Analyzer — Streamlit App

Runs your trained BiLSTM model to classify text as left or right leaning.

## Setup

1. **Install dependencies**
```bash
pip install streamlit numpy
```

2. **Folder structure** — keep everything together:
```
your_folder/
├── app.py
├── model_files/
│   ├── vocab_and_preprocessing.pkl
│   ├── emb.bin
│   ├── wih.bin  wih_r.bin
│   ├── whh.bin  whh_r.bin
│   ├── bih.bin  bih_r.bin
│   ├── bhh.bin  bhh_r.bin
│   ├── fcw.bin
│   └── fcb.bin
```

3. **Run locally**
```bash
streamlit run app.py
```

## Deploy online (free link)

### Option A — Streamlit Community Cloud (easiest)
1. Push this folder to a GitHub repo
2. Go to share.streamlit.io
3. Connect your repo → select `app.py` → Deploy
4. You get a free public link like `https://yourname-appname.streamlit.app`

### Option B — Railway / Render
Add a `requirements.txt`:
```
streamlit
numpy
```
Then deploy as a web service pointing to `streamlit run app.py --server.port $PORT --server.address 0.0.0.0`
