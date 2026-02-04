from selenium import webdriver
from selenium.webdriver.common.by import By
import time

# Open Chrome
driver = webdriver.Chrome()
driver.get("https://www.imdb.com/chart/top/")

time.sleep(5)  # wait for page load

# Get movie titles
movies = driver.find_elements(By.CSS_SELECTOR, "h3.ipc-title__text")

print("\nIMDb Top 10 Movies:\n")

count = 0
for movie in movies:
    text = movie.text
    if text[0].isdigit():
        print(text)
        count += 1
    if count == 10:
        break

time.sleep(3)
driver.quit()
