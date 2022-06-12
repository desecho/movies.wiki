### Workflows that take more than 1 minute to run

| Workflow            | Time   |
| ------------------- | ------ |
| Deployment          | 4 min  |
| Update IMDb Ratings | 5 min  |
| Update Watch Data   | 8 min  |
| Update Movie Data   | 25 min |

### Useful commands

Download the file first
```bash
curl https://api.stoplight.io/v1/versions/9WaNJfGpnnQ76opqe/export/oas.json > oas.json
```

#### Get a list of supported countries

```bash
cat oas.json | jq '.paths."/movie/{movie_id}/watch/providers".get.responses."200".schema.properties.results.properties | keys'
```

#### Get a list of watch monetization types

```bash
cat oas.json | jq '.paths."/discover/movie".get.parameters[] | select(.name == "with_watch_monetization_types").enum' 
```