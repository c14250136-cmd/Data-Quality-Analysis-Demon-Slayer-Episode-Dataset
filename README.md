# 📊 Data Quality Analysis: Demon Slayer Episode Dataset

Proyek ini melakukan analisis kualitas data menggunakan **Data Profiling** dan **Data Validation** pada dataset episode anime Demon Slayer untuk memastikan integritas dan kualitas data sebelum digunakan untuk analisis lebih lanjut.

## 🎯 Tujuan Project

- **Data Quality Assessment**: Menganalisis kualitas dataset 44 episode Demon Slayer
- **Data Profiling**: Eksplorasi mendalam terhadap karakteristik data episode
- **Data Validation**: Memastikan data memenuhi standar kualitas yang ditetapkan
- **Automated Quality Checks**: Implementasi sistem validasi otomatis menggunakan Great Expectations

## 📁 Dataset

Dataset berisi informasi lengkap 44 episode anime Demon Slayer dengan struktur:
- **Episode No.** (integer): Nomor episode (1-44)
- **Episode Name** (string): Nama/judul episode dalam bahasa Inggris
- **Plot** (string): Deskripsi detail alur cerita episode (sangat panjang)
- **Characters Appeared** (string): Daftar karakter yang muncul dalam episode

**Sample Data:**
```
Shape: (44, 4)
Columns: ['Episode No.', 'Episode Name', 'Plot', 'Characters Appeared']

Contoh record:
Episode No.: 1
Episode Name: "Cruelty" 
Plot: "Walking through an intense blizzard with his wounded sister..."
Characters: "Tanjiro Kamado, Nezuko Kamado, Kie Kamado, ..."
```

## 🛠️ Tools & Libraries

### Data Profiling
- **pandas-profiling/ydata-profiling**: Automated data profiling
- **pandas**: Data manipulation dan analysis
- **matplotlib/seaborn**: Data visualization

### Data Validation
- **Great Expectations**: Framework untuk data validation dan testing
- **JSON**: Export hasil validasi

## 🚀 Metodologi

### 1. Data Profiling
Menggunakan `ydata-profiling` untuk menghasilkan laporan komprehensif yang mencakup:

- **Overview**: Statistik dasar dataset
- **Variables Analysis**: Analisis setiap kolom/variabel
- **Interactions**: Hubungan antar variabel
- **Correlations**: Matriks korelasi
- **Missing Values**: Identifikasi data hilang
- **Duplicates**: Deteksi data duplikat

```python
from ydata_profiling import ProfileReport

# Generate comprehensive data profile
profile = ProfileReport(
    df, 
    title="Anime Episodes Data Quality Report",
    explorative=True
)
profile.to_file("anime_data_profile.html")
```

### 2. Data Validation dengan Great Expectations

Membuat **Expectation Suite** dengan 7 validasi utama:

```python
import great_expectations.expectations as gxe

suite = gx.ExpectationSuite(name="anime_episodes_suite")

# 1. Episode number tidak boleh null
suite.add_expectation(gxe.ExpectColumnValuesToNotBeNull(column="Episode No."))

# 2. Episode number dalam range valid (1-1000)
suite.add_expectation(gxe.ExpectColumnValuesToBeBetween(
    column="Episode No.", min_value=1, max_value=1000
))

# 3. Episode name tidak boleh kosong
suite.add_expectation(gxe.ExpectColumnValuesToNotBeNull(column="Episode Name"))

# 4. Plot description tidak boleh kosong  
suite.add_expectation(gxe.ExpectColumnValuesToNotBeNull(column="Plot"))

# 5. Characters appeared tidak boleh kosong
suite.add_expectation(gxe.ExpectColumnValuesToNotBeNull(column="Characters Appeared"))

# 6. Episode name length validation (3-100 characters)
suite.add_expectation(gxe.ExpectColumnValueLengthsToBeBetween(
    column="Episode Name", min_value=3, max_value=100
))

# 7. Plot description length validation (10-1000 characters)
suite.add_expectation(gxe.ExpectColumnValueLengthsToBeBetween(
    column="Plot", min_value=10, max_value=1000
))

# 8. Unique episode numbers (optional)
suite.add_expectation(gxe.ExpectColumnValuesToBeUnique(column="Episode No."))
```

## 📈 Hasil Analisis

### Data Profiling Results
- **Dataset Shape**: 44 rows × 4 columns
- **Missing Values**: Dianalisis per kolom
- **Data Types**: Validasi tipe data setiap kolom
- **Statistical Summary**: Mean, median, std, min/max values
- **Data Quality Score**: Overall assessment

### Data Validation Results
Dari 8 expectations yang dibuat:
- ✅ **7 Expectations PASSED**: Data quality baik
- ❌ **1 Expectation FAILED**: Episode uniqueness issue

**Issue Found:**
- **Duplicate Episode Numbers**: 100% unexpected count pada uniqueness check
- **Root Cause**: Kemungkinan multi-season numbering atau data entry error

## 🔧 Implementasi

### Setup Environment
```bash
pip install great-expectations
pip install ydata-profiling
pip install pandas matplotlib seaborn
```

### Workflow Execution
1. **Load Data**: Import CSV dataset
2. **Create Data Context**: Initialize Great Expectations
3. **Generate Profile**: Run automated profiling
4. **Define Expectations**: Setup data quality rules
5. **Validate Data**: Execute validation suite
6. **Generate Reports**: Export results

## 💡 Key Insights

1. **Data Completeness**: Semua kolom memiliki data lengkap (no null values)
2. **Data Consistency**: Format data konsisten across records  
3. **Data Uniqueness**: Issue dengan duplicate episode numbers perlu investigasi
4. **Data Validity**: Range values sesuai ekspektasi

## 🔄 Recommendations

1. **Fix Uniqueness Issue**: 
   - Investigate duplicate episode numbering
   - Consider season-episode composite key
   
2. **Enhance Validation**:
   - Add character name format validation
   - Implement plot quality scoring
   
3. **Automate Pipeline**:
   - Schedule regular data quality checks
   - Set up alerting for quality degradation

## 📚 LAMPIRAN
-   DATASET ASLI DARI KAGGLE : demon_slayer[1].csv
-   LINK COLAB Data Quality Analysis Demon Slayer Episode Dataset menggunakan greatexpectations : https://colab.research.google.com/drive/12okgzLzeKmrC9epW93_aiMulqlHJGxaQ?usp=sharing
-   TOOLS : https://greatexpectations.io/
