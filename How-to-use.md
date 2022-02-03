1. Download the whole code base:
```
git clone https://github.com/tsamridh86/vaccine-card-status-poller
```
2. Run:
```
pip install -r requirements.txt 
```
3. Open `config.yaml` and add / remove people with their name and registration number accordingly.
4. Change `duration` if required, set to a sensible default of `60` mins, any `number > 0` is supported (even decimals). Must be written in minutes.
5. Run:
```
python main.py
```