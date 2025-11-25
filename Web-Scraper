import requests
from bs4 import BeautifulSoup

# Step 1: Fetch the HTML content of the news site
url = "https://www.bbc.com/news"  # You can replace this with any news site
response = requests.get(url)
response.raise_for_status()

# Step 2: Parse the HTML using BeautifulSoup
soup = BeautifulSoup(response.text, 'html.parser')

# Step 3: Extract headlines (usually in <h2> or <h3> tags)
headlines = []
for h in soup.find_all(['h2', 'h3']):
    title = h.get_text(strip=True)
    if title:
        headlines.append(title)

# Step 4: Print headlines on the screen
print("\n📰 Top Headlines:\n")
for i, line in enumerate(headlines, 1):
    print(f"{i}. {line}")

# Step 5: Save headlines to a text file
with open("headlines.txt", "w", encoding="utf-8") as file:
    for i, line in enumerate(headlines, 1):
        file.write(f"{i}. {line}\n")

print(f"\n✅ Saved {len(headlines)} headlines to 'headlines.txt'")
