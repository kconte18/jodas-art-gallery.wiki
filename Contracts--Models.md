# interface ArtWork
{  
  id: string,  
  artist: string,  
  type: ArtType,  
  mainPicture: string,  
  pictures: string[]  
}

# enum ArtType
{  
  Print = "PRINT",  
  Painting = "PAINTING",  
  Other = "OTHER"  
}

# 