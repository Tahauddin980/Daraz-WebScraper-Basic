from selenium import webdriver
from selenium.webdriver.chrome.service import Service
from webdriver_manager.chrome import ChromeDriverManager
from selenium.webdriver.common.by import By
from docx import Document
import time

driver = webdriver.Chrome(service=Service(ChromeDriverManager().install()))
driver.get("https://www.daraz.pk/")

time.sleep(10)  

products = driver.find_elements(By.TAG_NAME, "a")
print("Total elements found (generic test):", len(products)) 

doc = Document()
doc.add_heading("Daraz Products Scraping", 0)

table = doc.add_table(rows=1, cols=1)
hdr_cells = table.rows[0].cells
hdr_cells[0].text = "Product Info"

for p in products:
    text = p.text.strip()
    if text:  
        row_cells = table.add_row().cells
        row_cells[0].text = text

# Save Word document
doc.save("Daraz_Products_Generic.docx")

driver.quit()

print("Data saved in Word table: Daraz_Products_Generic.docx")
