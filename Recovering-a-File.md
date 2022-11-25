To restore to a new place:
```
mkdir restore
cd restore
sudo simbur restore -d . directory
```

To copy a user's home after getting a new computer, set up simbur on the new computer an do:

```
mkdir restore
cd restore
sudo simbur restore -od . -u <old computer name> home/<username>
```

