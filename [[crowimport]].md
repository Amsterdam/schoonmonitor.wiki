1. Download the project: 
```
git clone https://github.com/Amsterdam/schoonmonitor.git
```
2. go to crowdownloader, install requirements and run 
```
cd crowdownloader
pip install requirements.txt
python downloadRounds.py results
```
3. start a docker postgres db by using:
```
docker-compose build database
docker-compose up database
```
3. go to importer, run load_xls_pg