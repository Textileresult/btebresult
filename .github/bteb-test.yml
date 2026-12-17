name: BTEB test
on: workflow_dispatch
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install requests gdown pdfplumber
      - name: Test
        shell: python
        run: |
          import re, sys, glob, html, requests, gdown, pdfplumber

          PAGE = "https://bteb.gov.bd/pages/static-pages/691997b2933eb65569dde217"

          r = requests.get(PAGE, timeout=60, headers={"User-Agent": "Mozilla/5.0"})
          print("বোর্ডের পাতা:", r.status_code)
          r.raise_for_status()

          links = []
          for url, text in re.findall(r'<a[^>]+href="([^"]*drive\.google\.com[^"]*)"[^>]*>(.*?)</a>', r.text, re.S):
              title = " ".join(html.unescape(re.sub(r"<[^>]+>", "", text)).split())
              if title.startswith("Diploma in Textile Engineering Examination") and not re.search("Rescrutiny|Correction", title):
                  links.append((title, html.unescape(url)))
          if not links:
              sys.exit("টেক্সটাইল রেজাল্টের লিংক পাওয়া যায়নি")

          title, url = links[0]
          print("সর্বশেষ:", title)
          gdown.download_folder(url=url, output="pdf", quiet=False)
          files = glob.glob("pdf/**/*.[pP][dD][fF]", recursive=True)
          if not files:
              sys.exit("কোনো PDF নামেনি")

          for f in files:
              with pdfplumber.open(f) as pdf:
                  text = "\n".join((p.extract_text() or "") for p in pdf.pages[:3])
              print("=====", f, "| রোল সদৃশ সংখ্যা:", len(re.findall(r"\b\d{6}\b", text)))
              print(text[:1500])
