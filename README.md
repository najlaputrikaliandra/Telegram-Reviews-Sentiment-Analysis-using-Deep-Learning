<h1>💬📊 Sentiment Analysis – Telegram Reviews</h1>

<hr>

<h2>👤 Identitas</h2>

<ul>
  <li><b>Nama:</b> Najla Putri Kaliandra Sabilillah</li>
  <li><b>Email:</b> najlakaliandra@gmail.com</li>
  <li><b>ID Dicoding:</b> najla_sabilillah</li>
</ul>

<hr>

<h2>📌 Deskripsi Proyek</h2>

<p>
Proyek ini merupakan implementasi <b>Sentiment Analysis</b> berbasis 
<b>Natural Language Processing (NLP)</b> untuk menganalisis sentimen 
ulasan pengguna Telegram.
</p>

<p>
Pipeline mencakup proses <b>scraping data</b>, preprocessing teks, 
training model deep learning, hingga tahap inference untuk prediksi sentimen.
</p>

<hr>

<h2>📂 Dataset</h2>

<ul>
  <li><b>Nama Dataset:</b> telegram_reviews</li>
  <li><b>Sumber:</b> Data hasil scraping Telegram</li>
  <li><b>Format:</b> CSV</li>
  <li><b>Isi Data:</b> Teks ulasan pengguna Telegram</li>
</ul>

<pre>
telegram_reviews.csv
</pre>

<hr>

<h2>🔎 Data Collection</h2>

<p>
Data dikumpulkan melalui proses scraping menggunakan notebook:
</p>

<pre>
Scraping_Telegram.ipynb
</pre>

<p>
Tahapan meliputi:
</p>

<ul>
  <li>Pengambilan data ulasan</li>
  <li>Penyimpanan dalam format CSV</li>
</ul>

<hr>

<h2>🧹 Text Preprocessing</h2>

<p>Proses preprocessing yang dilakukan:</p>

<ul>
  <li>Lowercasing</li>
  <li>Cleaning teks (menghapus simbol & karakter tidak perlu)</li>
  <li>Tokenization</li>
  <li>Padding sequence</li>
</ul>

<p>
Tokenizer disimpan dalam file:
</p>

<pre>
tokenizer.pkl
</pre>

<hr>

<h2>🧠 Model Architecture</h2>

<p>
Model dibangun menggunakan <b>TensorFlow / Keras</b> untuk klasifikasi sentimen.
</p>

<ul>
  <li>Embedding Layer</li>
  <li>Neural Network Layers</li>
  <li>Output Layer (Sentiment Classification)</li>
</ul>

<p><b>Loss Function:</b> Binary / Categorical Crossentropy</p>
<p><b>Optimizer:</b> Adam</p>

<p>
Model akhir disimpan sebagai:
</p>

<pre>
telegram_sentiment_model3.keras
</pre>

<hr>

<h2>📊 Model Evaluation</h2>

<p>Model dievaluasi menggunakan metrik klasifikasi seperti:</p>

<ul>
  <li>Accuracy</li>
  <li>Precision</li>
  <li>Recall</li>
  <li>F1-Score</li>
</ul>

<p>
Visualisasi performa model ditampilkan dalam notebook training.
</p>

<hr>

<h2>🔍 Inference</h2>

<p>
Proses inference dilakukan melalui notebook:
</p>

<pre>
Inference.ipynb
</pre>

<p>
Fitur inference meliputi:
</p>

<ul>
  <li>Input teks baru</li>
  <li>Tokenisasi menggunakan tokenizer tersimpan</li>
  <li>Prediksi sentimen</li>
  <li>Output skor probabilitas</li>
</ul>

<hr>

<h2>📁 Struktur Project</h2>

<pre>
├── Scraping_Telegram.ipynb
├── Sentiment_Analysis_Telegram.ipynb
├── Inference.ipynb
├── telegram_reviews.csv
├── telegram_sentiment_model3.keras
├── tokenizer.pkl
└── requirements.txt
</pre>

<hr>

<h2>🛠 Tech Stack</h2>

<ul>
  <li>🐍 Python</li>
  <li>🤖 TensorFlow</li>
  <li>🧠 Keras</li>
  <li>📊 Pandas</li>
  <li>🔤 NLP Preprocessing</li>
  <li>💾 Pickle (Tokenizer Serialization)</li>
</ul>

<hr>

<h2>🎯 Project Highlights</h2>

<ul>
  <li>✔ End-to-End NLP Pipeline</li>
  <li>✔ Data Scraping + Model Training</li>
  <li>✔ Tokenizer Serialization</li>
  <li>✔ Deployment-Ready Model (.keras)</li>
  <li>✔ Inference Notebook for Real-Time Prediction</li>
</ul>
