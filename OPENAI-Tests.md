```python
from moviesapp.openai.client import OpenAIClient
from moviesapp.openai.types import RecommendationRequest

client = OpenAIClient()

req = RecommendationRequest(
    liked_movies=["Inception", "The Matrix"],
    disliked_movies=["Twilight"],
    preferred_genre="Sci-Fi",
    year_range={"start": 2000, "end": 2023},
    min_rating=4,
    recommendations_number=5
)

result = client.get_movie_recommendations(req) 

print(result)
```