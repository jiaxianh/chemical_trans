# Chemical Ingredient Translator: Chinese → Russian

A Claude Code skill that translates chemical ingredient names (commonly used in cosmetics) from Chinese to Russian using PubChem and Wikidata APIs with **Excel batch processing support**.

## Overview

This skill provides accurate Russian translations of chemical names by combining two free APIs:
- **PubChem**: Identifies chemicals and provides scientific data
- **Wikidata**: Provides multilingual translations including Russian

## Features

- ✅ Translates chemical names from Chinese or English to Russian
- ✅ **Excel batch processing** - Process hundreds of ingredients at once
- ✅ Provides chemical information (molecular formula, weight, IUPAC name)
- ✅ Includes verification URLs for manual validation
- ✅ Supports CAS number lookup
- ✅ Text file batch processing mode
- ✅ No API keys required (both APIs are free)
- ✅ Comprehensive error handling
- ✅ Progress tracking and status reporting

## Installation

### Prerequisites

1. **Claude Code CLI** - Install from [claude.ai/claude-code](https://claude.ai/claude-code)
2. **Python libraries**:
   ```bash
   pip install requests pandas openpyxl
   ```

### Setup

1. Clone this repository:
   ```bash
   git clone https://github.com/jiaxianh/chemical_trans.git
   cd chemical_trans
   ```

2. The skill file `chem-translate-ru.md` will be automatically detected by Claude Code

## Usage

### Basic Translation

```bash
# Translate by English name
/chem-translate-ru glycerin

# Translate by Chinese name (if indexed in PubChem)
/chem-translate-ru 透明质酸
```

### Advanced Options

```bash
# Search by CAS number
/chem-translate-ru --cas 56-81-5

# Batch processing (text file)
/chem-translate-ru --batch ingredients.txt

# Excel batch processing
/chem-translate-ru --excel ingredients.xlsx

# Excel with custom column names
/chem-translate-ru --excel ingredients.xlsx --input-col "中文名称" --output-col "俄语翻译"

# Verbose output (show API details)
/chem-translate-ru niacinamide --verbose
```

### Excel Batch Processing

The Excel mode is perfect for processing large lists of ingredients:

**Input Excel Format:**
Your Excel file should have at least one column with chemical names:

| 中文名称 | 其他信息 |
|---------|---------|
| 透明质酸 | 保湿剂 |
| 烟酰胺 | 美白成分 |
| 水杨酸 | 去角质 |

**Command:**
```bash
/chem-translate-ru --excel ingredients.xlsx --input-col "中文名称"
```

**Output:**
Creates a new file `ingredients_translated.xlsx` with additional columns:

| 中文名称 | 其他信息 | Russian Translation | English Name | PubChem CID | Status |
|---------|---------|---------------------|--------------|-------------|---------|
| 透明质酸 | 保湿剂 | Гиалуроновая кислота | Hyaluronic Acid | 24759 | Success |
| 烟酰胺 | 美白成分 | Никотинамид | Nicotinamide | 936 | Success |
| 水杨酸 | 去角质 | салициловая кислота | Salicylic Acid | 338 | Success |

**Features:**
- ✅ Preserves all original columns
- ✅ Adds translation results in new columns
- ✅ Shows progress for each ingredient
- ✅ Includes success/failure status
- ✅ Rate limiting to respect API limits
- ✅ Saves results to new file (original file unchanged)

## Example Output

```
═══════════════════════════════════════════════════════
CHEMICAL TRANSLATION RESULT
═══════════════════════════════════════════════════════

Chinese Name: 透明质酸
English Name: Glycerol
Russian Translation: глицерин

Chemical Information:
  • PubChem CID: 753
  • Molecular Formula: C3H8O3
  • Molecular Weight: 92.09

Verification Sources:
  • PubChem: https://pubchem.ncbi.nlm.nih.gov/compound/753
  • Wikidata: Search for 'Glycerol' at https://www.wikidata.org

═══════════════════════════════════════════════════════
```

## Common Cosmetic Ingredients

| English Name | Russian Translation | PubChem CID |
|--------------|---------------------|-------------|
| Glycerol | глицерин | 753 |
| Nicotinamide | Никотинамид | 936 |
| Salicylic Acid | салициловая кислота | 338 |
| Retinol | Ретинол | 445354 |
| Hyaluronic Acid | Гиалуроновая кислота | 24759 |

## How It Works

1. **Search PubChem**: Identifies the chemical by name or CAS number, retrieves the compound ID (CID) and English name
2. **Query Wikidata**: Uses the English name to find the Russian translation from Wikidata's multilingual database
3. **Get Chemical Info**: Retrieves molecular formula, weight, and IUPAC name from PubChem
4. **Format Results**: Displays translation with verification URLs

## Technical Details

### APIs Used

- **PubChem REST API**: `https://pubchem.ncbi.nlm.nih.gov/rest/pug`
  - No authentication required
  - Rate limit: 5 requests/second

- **Wikidata API**: `https://www.wikidata.org/w/api.php`
  - No authentication required
  - Requires User-Agent header
  - Generous rate limits

### Rate Limiting

The skill implements 0.2 second delays between API calls to respect rate limits.

### Error Handling

The skill handles:
- Chemical not found in database
- No Russian translation available
- Multiple compound matches
- API rate limit exceeded
- Network/API errors

## Limitations

- Chinese names may not be indexed in PubChem; use English names or CAS numbers as fallback
- Russian translations depend on Wikidata's database completeness
- Some rare chemicals may not have Wikidata entries
- Common cosmetic ingredients have high success rates

## Development

### Testing

A complete workflow test is included:

```bash
python3 test_complete_workflow.py
```

This tests the full translation pipeline with common chemicals.

### Project Structure

```
chemical_trans/
├── README.md                      # This file
├── chem-translate-ru.md          # Main skill file
└── test_complete_workflow.py     # Test script
```

## Contributing

Contributions are welcome! Please feel free to submit issues or pull requests.

## License

MIT License - feel free to use and modify as needed.

## Acknowledgments

- **PubChem**: Free chemical database by NCBI
- **Wikidata**: Free multilingual knowledge base
- **Claude Code**: AI-powered CLI tool by Anthropic

## Support

For issues or questions:
- Open an issue on GitHub
- Check the skill documentation in `chem-translate-ru.md`

---

**Version**: 2.0.0
**Last Updated**: January 2026
