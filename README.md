add 		`<UseLowTrustEntryPoint>True</UseLowTrustEntryPoint>`
to
```
    <ProjectReference Include="..\Net9UwpSample\Net9UwpSample.csproj">
		<UseLowTrustEntryPoint>True</UseLowTrustEntryPoint>
      <PublishProfile Condition="'$(Configuration)|$(Platform)'=='Release|x64'">Properties\PublishProfiles\FolderProfile.pubxml</PublishProfile>
    </ProjectReference>
```
