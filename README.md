## Guillermo Ruiz de Azua

Mathematical Engineering & AI student at ICAI – Universidad Pontificia Comillas, Madrid.

I like machine learning that leaves the notebook: models running on a drone, a robot or a live
data stream. Lately I have been working on NLP with transformers, localization and planning in
ROS 2, and real-time data pipelines.

<a href="https://www.linkedin.com/in/gruizdeazua"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>

---

### 🏆 [BackTogether](https://github.com/Hackatoneros/BackTogether) · Track winner, Leukerbad Robotics Hackathon 2026

<img src="https://raw.githubusercontent.com/Hackatoneros/BackTogether/main/docs/demo.gif" alt="BackTogether demo" width="640">

A parent sends a photo of their child from their phone. A drone searches the area, recognises
the child by face and guides a ROS robot to them. The robot talks with the child through a voice
agent and opens a video call with the parents. Built in three days and demoed live on the real robots.

- **Reverse-engineered the HoverAir X1**, which has no public SDK: BLE commands, Wi-Fi RPC and the
  H.264 video stream, wrapped in our own Python SDK with geofence, battery and link-loss safety rules.
- **Offline recognition on a laptop CPU** (YuNet, SFace, YOLOX) while the drone flies a lawnmower sweep.
- **Drone-to-robot handoff**: the child's position becomes a navigation goal, and the robot drives
  there with SLAM and lidar obstacle avoidance.

`Python` `ROS` `OpenCV` `Gemini Live` `Docker`

---

### [Financial tweet → trading alert](https://github.com/ICAI-IMAT-NLP1/final-project-nlp-deep-learning)

Multimodal NLP pipeline. It takes a financial tweet, optionally with an image, and returns a
structured alert:

```
$NVDA just crushed earnings with record data-center revenue...   →   ASSET | CLASS | BIAS | SIGNAL
```

- **Image captioning and alert writing** with Qwen2.5-VL, one model shared by both steps.
- **BiLSTM NER** that tags the asset and its class: company, index, crypto, commodity, currency...
- **Sentiment analysis** from FinBERT plus an LSTM, using both the tweet and the image caption.
- CLI for single tweets or CSV batches, with the trained weights on Hugging Face Hub.

`PyTorch` `Hugging Face` `Qwen2.5-VL` `FinBERT`

---

### [RMA Lab](https://github.com/prialgon/RMA_Lab) · Autonomous TurtleBot3

<table>
<tr>
<td width="260"><img src="https://raw.githubusercontent.com/prialgon/RMA_Lab/master/docs/demo_preview.gif" alt="TurtleBot3 following a planned path" width="240"></td>
<td>

The robot starts at an unknown pose in a known map, finds out where it is, plans a path and
drives to the goal. Runs in CoppeliaSim and on the real robot.

- **Global localization** with a 3000-particle LiDAR filter, DBSCAN to detect convergence and
  automatic reset when the likelihood drops.
- **Filter core ported to C++** (Eigen + nanobind) for speed.
- **PRM + A\*** planning with path smoothing and pure pursuit control.

`ROS 2` `C++` `Python` `CoppeliaSim`

</td>
</tr>
</table>

---

### [Real-time crypto pipeline](https://github.com/gra1111/Big_data_final_project)

Streaming and batch pipeline for DOGEUSD on AWS.

```mermaid
flowchart LR
    A[Binance] --> B[Kafka] --> C["Spark Streaming<br/>5-min VWAP"] --> D[Timestream] --> E[Grafana]
    F[TradingView] --> G[S3] --> H["Glue<br/>bronze → silver → gold"] --> I[QuickSight]
```

- **Streaming**: VWAP over 5-minute windows with Spark Structured Streaming.
- **Batch**: medallion architecture with SMA, EMA, RSI and MACD computed on AWS Glue.

`Kafka` `Spark` `AWS Glue` `Timestream`

---

### Stack

<p>
  <img src="https://skillicons.dev/icons?i=py,cpp,pytorch,sklearn,opencv,ros,postgres,kafka,aws,docker,linux,git" alt="Stack">
</p>

<p>
  <img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face">
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy">
  <img src="https://img.shields.io/badge/Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white" alt="Spark">
  <img src="https://img.shields.io/badge/Gurobi-EE3524?style=flat-square" alt="Gurobi">
  <img src="https://img.shields.io/badge/OR--Tools-4285F4?style=flat-square&logo=google&logoColor=white" alt="OR-Tools">
</p>
