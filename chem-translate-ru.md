# Chemical Ingredient Translator: Chinese → Russian

**Skill Name**: chem-translate-ru
**Version**: 3.0.0
**Description**: Translates Chinese chemical ingredient names (cosmetics) to Russian using PubChem + Wikidata APIs with Excel batch processing support
**Tags**: chemistry, translation, cosmetics, api, pubchem, wikidata, excel
**Dependencies**: Python requests, pandas, openpyxl libraries

---

## Quick Start

```bash
# Basic usage
/chem-translate-ru 透明质酸

# With CAS number
/chem-translate-ru --cas 9004-61-9

# Batch mode (text file)
/chem-translate-ru --batch ingredients.txt

# Excel batch mode
/chem-translate-ru --excel input.xlsx

# Excel with custom columns
/chem-translate-ru --excel input.xlsx --input-col "中文名称" --output-col "俄语翻译"

# Verbose output
/chem-translate-ru 烟酰胺 --verbose
```

---

## Instructions for Claude Code

When this skill is invoked, follow these steps to translate Chinese chemical ingredient names to Russian:

### Step 1: Parse Input and Validate

1. Extract the chemical name from the user's input
2. Check for optional flags:
   - `--cas`: User provided a CAS number instead of chemical name
   - `--batch`: Process multiple ingredients from a text file (one per line)
   - `--excel`: Process ingredients from an Excel file
   - `--input-col`: Excel column name for input (default: first column or "Chinese Name")
   - `--output-col`: Excel column name for output (default: "Russian Translation")
   - `--verbose`: Show detailed API responses and processing steps
3. Validate that input is not empty
4. If batch mode (text file), read the file and process each line separately
5. If Excel mode, read the Excel file and process each row

### Step 2: Search PubChem for Compound

Use the PubChem REST API to search for the chemical compound:

**API Endpoint**: `https://pubchem.ncbi.nlm.nih.gov/rest/pug/compound/name/{chemical_name}/cids/JSON`

**Python Code**:
```python
import requests
import urllib.parse
import time
import re

def search_chemical(chemical_name):
    """Search PubChem for compound by name (Chinese or English), return CID(s) and English name"""
    base_url = "https://pubchem.ncbi.nlm.nih.gov/rest/pug"

    # URL-encode the name
    encoded_name = urllib.parse.quote(chemical_name)

    # Search endpoint
    search_url = f"{base_url}/compound/name/{encoded_name}/cids/JSON"

    try:
        response = requests.get(search_url, timeout=10)

        if response.status_code == 200:
            data = response.json()
            cids = data.get('IdentifierList', {}).get('CID', [])
            if cids:
                # Get English name from PubChem
                cid = cids[0]
                time.sleep(0.2)  # Rate limiting

                props_url = f"{base_url}/compound/cid/{cid}/property/Title/JSON"
                props_response = requests.get(props_url, timeout=10)

                if props_response.status_code == 200:
                    props_data = props_response.json()
                    english_name = props_data.get('PropertyTable', {}).get('Properties', [{}])[0].get('Title', '')
                    return {'cids': cids, 'english_name': english_name}

            return None
        elif response.status_code == 404:
            return None
        else:
            return {"error": f"API returned status {response.status_code}"}
    except requests.exceptions.Timeout:
        return {"error": "Request timed out after 10 seconds"}
    except requests.exceptions.RequestException as e:
        return {"error": f"Network error: {str(e)}"}
    except Exception as e:
        return {"error": f"Unexpected error: {str(e)}"}
```

**Rate Limiting**: Add 0.2 second delay between API calls to respect PubChem's 5 requests/second limit.

### Step 3: Get Russian Translation from Wikidata

Use Wikidata to find the Russian translation of the chemical name:

**API Endpoints**:
- Search: `https://www.wikidata.org/w/api.php?action=wbsearchentities`
- Get labels: `https://www.wikidata.org/w/api.php?action=wbgetentities`

**Python Code**:
```python
def get_russian_from_wikidata(english_name):
    """Get Russian translation from Wikidata"""

    # IMPORTANT: Wikidata requires a User-Agent header
    headers = {
        'User-Agent': 'ChemicalTranslationBot/1.0 (Educational/Research Purpose)'
    }

    # Step 1: Search for the entity
    search_url = "https://www.wikidata.org/w/api.php"
    search_params = {
        'action': 'wbsearchentities',
        'search': english_name,
        'language': 'en',
        'format': 'json',
        'limit': 1
    }

    try:
        response = requests.get(search_url, params=search_params, headers=headers, timeout=10)

        if response.status_code != 200:
            return None

        data = response.json()

        if not data.get('search'):
            return None

        # Get entity ID
        entity_id = data['search'][0]['id']

        # Step 2: Get Russian label
        time.sleep(0.2)  # Rate limiting

        entity_params = {
            'action': 'wbgetentities',
            'ids': entity_id,
            'props': 'labels',
            'languages': 'ru',
            'format': 'json'
        }

        response = requests.get(search_url, params=entity_params, headers=headers, timeout=10)

        if response.status_code != 200:
            return None

        data = response.json()
        russian_label = data.get('entities', {}).get(entity_id, {}).get('labels', {}).get('ru', {}).get('value')

        return russian_label

    except Exception as e:
        return None
```

### Step 4: Get Additional Chemical Information

Retrieve molecular formula, weight, and IUPAC name:

**API Endpoint**: `https://pubchem.ncbi.nlm.nih.gov/rest/pug/compound/cid/{cid}/property/MolecularFormula,MolecularWeight,IUPACName/JSON`

**Python Code**:
```python
def get_chemical_info(cid):
    """Get molecular formula, weight, and IUPAC name"""
    base_url = "https://pubchem.ncbi.nlm.nih.gov/rest/pug"
    properties = "MolecularFormula,MolecularWeight,IUPACName"
    info_url = f"{base_url}/compound/cid/{cid}/property/{properties}/JSON"

    # Rate limiting
    time.sleep(0.2)

    try:
        response = requests.get(info_url, timeout=10)

        if response.status_code == 200:
            data = response.json()
            props = data.get('PropertyTable', {}).get('Properties', [{}])[0]
            return {
                'formula': props.get('MolecularFormula', 'N/A'),
                'weight': props.get('MolecularWeight', 'N/A'),
                'iupac': props.get('IUPACName', 'N/A')
            }
        else:
            return {'formula': 'N/A', 'weight': 'N/A', 'iupac': 'N/A'}
    except Exception as e:
        return {'formula': 'N/A', 'weight': 'N/A', 'iupac': 'N/A'}
```

### Step 5: Format and Display Results

When translation is successful, format the output as follows:

**Python Code**:
```python
def format_success_output(chinese_name, english_name, russian_name, cid, chem_info):
    """Format successful translation result"""
    output = []
    output.append("═" * 55)
    output.append("CHEMICAL TRANSLATION RESULT")
    output.append("═" * 55)
    output.append("")
    output.append(f"Chinese Name: {chinese_name}")
    output.append(f"English Name: {english_name}")
    output.append(f"Russian Translation: {russian_name}")
    output.append("")

    output.append("Chemical Information:")
    output.append(f"  • PubChem CID: {cid}")
    output.append(f"  • Molecular Formula: {chem_info['formula']}")
    output.append(f"  • Molecular Weight: {chem_info['weight']}")
    if chem_info['iupac'] != 'N/A':
        output.append(f"  • IUPAC Name: {chem_info['iupac']}")
    output.append("")

    output.append("Verification Sources:")
    output.append(f"  • PubChem: https://pubchem.ncbi.nlm.nih.gov/compound/{cid}")
    output.append(f"  • Wikidata: Search for '{english_name}' at https://www.wikidata.org")
    output.append("")
    output.append("═" * 55)

    return "\n".join(output)
```

### Step 6: Excel Batch Processing

When `--excel` flag is provided, process ingredients from an Excel file:

**Python Code**:
```python
import pandas as pd

def process_excel_batch(excel_file, input_col=None, output_col="Russian Translation", verbose=False):
    """Process chemical translations from Excel file"""

    # Read Excel file
    try:
        df = pd.read_excel(excel_file)
    except Exception as e:
        print(f"❌ Error reading Excel file: {e}")
        return None

    # Determine input column
    if input_col is None:
        # Use first column by default
        input_col = df.columns[0]
    elif input_col not in df.columns:
        print(f"❌ Column '{input_col}' not found in Excel file")
        print(f"Available columns: {', '.join(df.columns)}")
        return None

    # Add output columns
    df[output_col] = ""
    df["English Name"] = ""
    df["PubChem CID"] = ""
    df["Status"] = ""

    print(f"Processing {len(df)} ingredients from Excel...")
    print(f"Input column: {input_col}")
    print("=" * 60)

    return df, input_col, output_col
```

**Complete Excel Processing Workflow**:
```python
def translate_excel_batch(excel_file, input_col=None, output_col="Russian Translation", verbose=False):
    """Complete workflow for Excel batch translation"""

    # Step 1: Load Excel file
    result = process_excel_batch(excel_file, input_col, output_col, verbose)
    if result is None:
        return

    df, input_col, output_col = result

    # Step 2: Process each row
    success_count = 0
    fail_count = 0

    for idx, row in df.iterrows():
        chemical_name = str(row[input_col]).strip()

        if not chemical_name or chemical_name == 'nan':
            df.at[idx, "Status"] = "Empty"
            continue

        print(f"\n[{idx+1}/{len(df)}] Processing: {chemical_name}")

        # Try translation
        result = translate_chemical_simple(chemical_name)

        if result and result.get('russian'):
            df.at[idx, output_col] = result['russian']
            df.at[idx, "English Name"] = result.get('english', '')
            df.at[idx, "PubChem CID"] = result.get('cid', '')
            df.at[idx, "Status"] = "Success"
            success_count += 1
            print(f"  ✅ {result['russian']}")
        else:
            df.at[idx, "Status"] = "Failed"
            fail_count += 1
            print(f"  ❌ Translation failed")

        # Rate limiting
        time.sleep(0.5)

    # Step 3: Save results
    output_file = excel_file.replace('.xlsx', '_translated.xlsx')
    df.to_excel(output_file, index=False)

    print("\n" + "=" * 60)
    print("BATCH TRANSLATION COMPLETE")
    print("=" * 60)
    print(f"Total processed: {len(df)}")
    print(f"Successful: {success_count}")
    print(f"Failed: {fail_count}")
    print(f"\nOutput saved to: {output_file}")

    return df

def translate_chemical_simple(input_name):
    """Simplified translation function for batch processing"""

    # Try PubChem first
    result = search_chemical(input_name)

    if result and 'error' not in result:
        cid = result['cids'][0]
        english_name = result['english_name']

        # Get Russian from Wikidata
        russian_name = get_russian_from_wikidata(english_name)

        if russian_name:
            return {
                'input': input_name,
                'english': english_name,
                'russian': russian_name,
                'cid': cid
            }

    # If PubChem fails, try Wikidata directly
    russian_name = get_russian_from_wikidata(input_name)
    if russian_name:
        return {
            'input': input_name,
            'english': input_name,
            'russian': russian_name,
            'cid': 'N/A'
        }

    return None
```

---

Handle these 5 error scenarios with clear, helpful messages:

### 1. Chemical Not Found in Database

**When**: PubChem returns no results for the search query

**Response**:
```
❌ Chemical not found in PubChem database

Chemical name: {input}

Troubleshooting suggestions:
  • Try using the English or INCI name instead
  • Provide the CAS number: /chem-translate-ru --cas [CAS-NUMBER]
  • Check for typos in the Chinese name
  • Some rare ingredients may not be in PubChem

Example: /chem-translate-ru --cas 9004-61-9
```

### 2. No Russian Translation Available

**When**: Compound found but no Cyrillic synonyms exist

**Response**:
```
⚠️  Chemical found, but no Russian translation available

Chinese Name: {input}
PubChem CID: {cid}

English/INCI Names:
  • {english_name_1}
  • {english_name_2}

Chemical Information:
  • Molecular Formula: {formula}
  • Molecular Weight: {weight}

Verification Source:
  • PubChem: https://pubchem.ncbi.nlm.nih.gov/compound/{cid}

Note: You may need to manually translate from English or consult specialized chemical databases.
```

### 3. Multiple Compound Matches

**When**: Search returns multiple CIDs (ambiguous name)

**Response**:
```
⚠️  Multiple compounds found for: {input}

Please specify which compound by using its CAS number:

1. Compound CID {cid1} - {primary_name_1}
   CAS: {cas_1}
   Command: /chem-translate-ru --cas {cas_1}

2. Compound CID {cid2} - {primary_name_2}
   CAS: {cas_2}
   Command: /chem-translate-ru --cas {cas_2}

Visit PubChem to compare: https://pubchem.ncbi.nlm.nih.gov
```

### 4. API Rate Limit Exceeded

**When**: Too many requests in short time (>5 per second)

**Response**:
```
⏱️  Rate limit exceeded

PubChem allows 5 requests per second. Please wait a moment and try again.

Implementing exponential backoff: retrying in {delay} seconds...
```

**Action**: Implement exponential backoff (1s, 2s, 4s, 8s) with up to 3 retries.

### 5. Network or API Errors

**When**: Connection timeout, server error, or unexpected response

**Response**:
```
❌ API Error

Error type: {error_type}
Details: {error_message}

Troubleshooting:
  • Check your internet connection
  • Verify PubChem API is accessible: https://pubchem.ncbi.nlm.nih.gov
  • Try again in a few moments
  • If problem persists, the API may be temporarily unavailable

You can also try searching manually at: https://pubchem.ncbi.nlm.nih.gov
```

---

## Advanced Usage Options

### Batch Mode

Process multiple ingredients from a text file:

```bash
/chem-translate-ru --batch ingredients.txt
```

**File Format** (one ingredient per line):
```
透明质酸
烟酰胺
维生素C
视黄醇
```

**Behavior**: Process each line sequentially with rate limiting between requests.

### CAS Number Lookup

Search by CAS Registry Number instead of Chinese name:

```bash
/chem-translate-ru --cas 9004-61-9
```

**API Endpoint**: `https://pubchem.ncbi.nlm.nih.gov/rest/pug/compound/name/{cas_number}/cids/JSON`

### Verbose Mode

Show detailed API responses and processing steps:

```bash
/chem-translate-ru 透明质酸 --verbose
```

**Output includes**:
- Raw API responses
- All synonyms found (not just Russian)
- Processing timestamps
- API call details

---

## Complete Workflow Example

Here's the complete Python workflow for translating a chemical:

```python
def translate_chemical(input_name, verbose=False):
    """Main workflow for translating chemical name to Russian"""

    print(f"Searching for: {input_name}")

    # Step 1: Search PubChem for compound (get CID and English name)
    result = search_chemical(input_name)

    if result is None:
        print("❌ Chemical not found in PubChem database")
        print("Try using the English/INCI name or CAS number")
        return None

    if isinstance(result, dict) and 'error' in result:
        print(f"❌ API Error: {result['error']}")
        return None

    cid = result['cids'][0]
    english_name = result['english_name']

    if verbose:
        print(f"Found CID: {cid}")
        print(f"English name: {english_name}")

    # Step 2: Get Russian translation from Wikidata
    russian_name = get_russian_from_wikidata(english_name)

    if not russian_name:
        print("⚠️  Chemical found in PubChem, but no Russian translation in Wikidata")
        print(f"English name: {english_name}")
        print(f"PubChem: https://pubchem.ncbi.nlm.nih.gov/compound/{cid}")
        return None

    if verbose:
        print(f"Russian translation: {russian_name}")

    # Step 3: Get chemical info from PubChem
    chem_info = get_chemical_info(cid)

    # Step 4: Format and display
    output = format_success_output(input_name, english_name, russian_name, cid, chem_info)
    print(output)

    return {
        'input': input_name,
        'english': english_name,
        'russian': russian_name,
        'cid': cid,
        'info': chem_info
    }
```

---

## Test Cases & Reference Table

### Common Cosmetic Ingredients for Testing

| Chinese Name | Expected Russian Translation | PubChem CID | Notes |
|--------------|------------------------------|-------------|-------|
| 透明质酸 | Гиалуроновая кислота | 24759 | Hyaluronic acid |
| 烟酰胺 | Никотинамид | 936 | Niacinamide |
| 视黄醇 | Ретинол | 445354 | Retinol/Vitamin A |
| 水杨酸 | Салициловая кислота | 338 | Salicylic acid |
| 甘油 | Глицерин | 753 | Glycerin |
| 尿囊素 | Аллантоин | 204 | Allantoin |
| 泛醇 | Пантенол | 4678 | Panthenol |
| 角鲨烷 | Сквалан | 8193 | Squalane |
| 神经酰胺 | Церамиды | 5702250 | Ceramides |
| 抗坏血酸 | Аскорбиновая кислота | 54670067 | Vitamin C |

### Verification Steps

1. **Test basic translation**:
   ```bash
   /chem-translate-ru 透明质酸
   ```
   Expected: "Гиалуроновая кислота" with PubChem CID 24759

2. **Test error handling** (non-existent chemical):
   ```bash
   /chem-translate-ru 随机文字测试
   ```
   Expected: "Chemical not found" error message

3. **Test CAS lookup**:
   ```bash
   /chem-translate-ru --cas 9004-61-9
   ```
   Expected: Hyaluronic acid translation

4. **Verify URLs are clickable** and lead to correct PubChem pages

5. **Test rate limiting** with multiple rapid queries

---

## Installation & Dependencies

### Required Python Library

This skill requires the `requests` library for API calls:

```bash
pip install requests
```

Or if using Python 3:
```bash
pip3 install requests
```

### Skill Installation

1. This skill file should be located at: `/Users/admin/Projects/化学成分翻译/chem-translate-ru.md`
2. Claude Code will automatically detect and load the skill
3. Invoke with: `/chem-translate-ru [chemical_name]`

### No API Key Required

Both PubChem and Wikidata REST APIs are free and require no authentication or API key registration. However, Wikidata requires a User-Agent header in requests.

---

## Implementation Notes

### Key Design Decisions

1. **Dual API approach**: Uses PubChem for chemical identification and Wikidata for Russian translations
2. **Free APIs**: Both PubChem and Wikidata require no API keys
3. **User-Agent required**: Wikidata requires proper User-Agent header in requests
4. **Source verification**: Provides PubChem and Wikidata URLs for manual validation
5. **Rate limiting**: 0.2s delay between calls to respect API limits

### API Endpoints Used

**PubChem**:
- **Search by name**: `/rest/pug/compound/name/{name}/cids/JSON`
- **Get properties**: `/rest/pug/compound/cid/{cid}/property/{properties}/JSON`

**Wikidata**:
- **Search entities**: `/w/api.php?action=wbsearchentities`
- **Get labels**: `/w/api.php?action=wbgetentities`

### Limitations

- Chinese names may not be indexed in PubChem; use English names or CAS numbers as fallback
- Russian translations depend on Wikidata's multilingual database completeness
- Some rare chemicals may not have Wikidata entries
- API rate limits: PubChem 5 req/sec, Wikidata has generous limits

### Tips for Best Results

- If Chinese name fails, try the English/INCI name directly
- For ambiguous results, use CAS number lookup
- Verify translations using provided PubChem and Wikidata URLs
- For batch processing, ensure one ingredient per line
- Common cosmetic ingredients have high success rates

---

## Success Criteria

✅ Translates common cosmetic ingredients from Chinese to Russian
✅ Provides verification URLs for all translations
✅ Handles errors gracefully with helpful messages
✅ Works without API keys or authentication
✅ Respects API rate limits
✅ Output is clear and easy to copy/paste

---

**End of Skill Documentation**



