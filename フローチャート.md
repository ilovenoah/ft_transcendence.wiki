```mermaid
graph TD;
 A[Signup]-->B(Success?);
 B--Yes-->C[Signup successful];
 B--No-->A[Signup];
 D[Login]-->E(Success?);
 E--Yes-->F[Login successful];
 E--No-->D;
 G[Profile]-->H(Logged in?);
 H--Yes-->I[Disply Profile page];
 H--No-->O[Login];
 J[Logout]-->K[Top];
 L[Edit Profile]-->M(Logged in?);
 M--Yes-->N[Disply Edit Profile page];
 M--No-->O;
 N-->P(Success?);
 P--Yes-->Q[Saved];
 P--No-->N;
```