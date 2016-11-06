#Statistics

### * To cut each character into a new line
```bash
fold -w1
```

### * To cut each character into a new line (utf-8 supported)
```bash
sed 's/\(.\)/\1\n/g'
```

### * Sum up
```bash
# ascii version
cat <text file> | fold -w1 | sort | uniq -c | sort -k1
# utf-8 version
cat <text file> | sed 's/\(.\)/\1\n/g' | sort | uniq -c | sort -k1
```

### * Merge each two lines into one
```bash
cat file | paste -d '\t' - -
```