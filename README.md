
# Hotel Sentiment Analysis

Sentiment and aspect-based analysis of hotel reviews using big data analytics.

## Project Overview
This project analyzes customer-generated reviews collected from online platforms to compare service quality perceptions between luxury hotels.

The system applies sentiment analysis and aspect-based text analytics to extract customer emotions related to different service dimensions.

## Data Source
- YouTube comments collected using YouTube Data API v3

## Tools and Technologies
- Python
- Google Colab
- YouTube Data API

## Example: Data Collection Code
```python
import os
from googleapiclient.discovery import build

API_KEY = "YOUR_API_KEY_HERE"
VIDEO_ID = "<VIDEO_ID>"

def get_video_comments(video_id: str, api_key: str, max_results_per_page: int = 100) -> list[str]:
    """
    取得指定 YouTube 影片的所有『頂層留言』（top-level comments）。
    會自動翻頁直到沒有下一頁為止。
    """
    # 1) 在函式**內部**建立 client，確保作用域正確
    youtube = build("youtube", "v3", developerKey=api_key)

    comments: list[str] = []

    # 2) 建立初始請求
    request = youtube.commentThreads().list(
        part="snippet",
        videoId=video_id,
        textFormat="plainText",
        maxResults=max_results_per_page
    )

    # 3) 逐頁抓取
    while request is not None:
        response = request.execute()

        for item in response.get("items", []):
            # 每個 thread 的頂層留言文字在這裡
            text = item["snippet"]["topLevelComment"]["snippet"]["textDisplay"]
            comments.append(text)

        # 4) 取下一頁請求（若有）
        request = youtube.commentThreads().list_next(previous_request=request, previous_response=response)

    return comments


if __name__ == "__main__":
    comments = get_video_comments(VIDEO_ID, API_KEY)

    # 輸出到檔案
    with open("comments.txt", "w", encoding="utf-8") as f:
        for c in comments:
            f.write(c.replace("\n", " ").strip() + "\n")

    print(f"Saved {len(comments)} comments to comments.txt")
