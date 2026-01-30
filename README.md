 커밋 내용

  feat: add button-radius design token for independent button styling

  - Add --button-radius CSS variable to globals.css
  - Update button.tsx to use rounded-[var(--button-radius)]
  - Remove redundant rounded-md from size variants
  - Update primary color and radius values

  변경된 파일

  | 파일                                       | 변경 내용                                    |
  |--------------------------------------------|----------------------------------------------|
  | apps/v4/styles/globals.css                 | --button-radius 토큰 추가, primary 컬러 변경 |
  | apps/v4/registry/new-york-v4/ui/button.tsx | 토큰 기반 radius 적용                        |
  | apps/v4/app/layout.tsx                     | 레이아웃 설정                                |
  | apps/v4/components.json                    | 컴포넌트 설정                                |
