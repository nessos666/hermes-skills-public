# Corruption Loop Diagnostic Pattern

## When to Use
Trading bot logs profitable trades but broker account shows losses.
System works initially, degrades after days. Pattern repeats after "fixes".

## Diagnostic Steps

### Step 1: Compare CSV vs Broker
```python
# Get local trades from CSVs
csv_trades = parse_csv('trades_*.csv')
# Get broker trades from API
broker_trades = api.get_trade_history()

# Find mismatches
csv_ids = set(t['order_id'] for t in csv_trades)
broker_ids = set(str(t['id']) for t in broker_trades)

phantom = csv_ids - broker_ids  # Trades that exist locally but NOT in broker
unlogged = broker_ids - csv_ids  # Trades broker knows but CSV doesn't
```

### Step 2: Count Simulated vs Real Exits
```python
simulated = [e for e in exits if e['simulated_exit'] == 'true']
confirmed = [e for e in exits if e['broker_exit_confirmed'] == 'true']
# If simulated ratio > 0%: SYSTEM IS CONTAMINATED
```

### Step 3: Detect Shadow Loops
```python
# Count repeated trade analyses in shadow logs
trade_ids = re.findall(r'Trade (\d+)', shadow_log_content)
id_counts = Counter(trade_ids)
# If max_repeats > 100: ENDLESS LOOP — trades never marked as analyzed
```

### Step 4: Corruption Score (0-100)
```
-10 per simulated exit
-20 per phantom trade (CSV but not broker)
-5 per shadow loop with >100 repeats
-5 if reconciliation match < 100%
Score < 80: SYSTEM KONTAMINIERT
```

## Root Cause Classes (from BOOST investigation)
1. **Append-only CSV as shared state** between Live/Shadow/Research
2. **No broker verification** for exits (simulated_exit=true)
3. **Historical signals treated as live** (scan_end=0)
4. **Shadow retry without dead-letter queue** (analyzed.add() never reached)
