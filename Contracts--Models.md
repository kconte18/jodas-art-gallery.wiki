# interface ArtWork
{
  id: string,
  artist: string,
  type: ArtType,
  mainPicture: string,
  pictures: List<string>
}

# enum ArtType
{
  Print = "PRINT",
  Painting = "PAINTING",
  Other = "OTHER"
}

# 